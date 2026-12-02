# LLD: Design a Parking Lot

A bike with plate `MH01` arrives at a lot with one bike spot, one car spot, and one bus spot. The lot reserves the bike spot and issues a ticket. At checkout, the lot uses the ticket to calculate the fee and free the spot for the next vehicle.

## 1. Requirements

- Park bikes, cars, and buses across multiple floors. Search floors in order and choose the smallest free spot that fits on the first floor with availability.
- Return an empty ticket when all compatible spots are occupied. Record the spot, floor, vehicle, and entry time when parking succeeds.
- Calculate the fee at checkout using either hourly or flat pricing. Release the reservation after calculating the fee.
- Protect spot allocation and release on each floor with the same mutex. Assume the layout is fixed and each active ticket has a single caller responsible for checkout.

## 2. Class design

```mermaid
classDiagram
    class ParkingLot {
        +park(vehicle) Ticket
        +unpark(ticket) double
    }
    class Floor {
        +allocateSpot(vehicle) ParkingSpot*
        +releaseSpot(spot)
    }
    class ParkingSpot {
        +canFit(vehicle) bool
        +isFree() bool
        +assign()
        +release()
    }
    class Vehicle
    class Ticket
    class FeeStrategy {
        <<abstract>>
        +calculate(ticket, exitTime) double
    }
    class HourlyFeeStrategy
    class FlatFeeStrategy

    ParkingLot *-- Floor : owns
    Floor *-- ParkingSpot : owns
    ParkingLot ..> Ticket : issues
    ParkingLot --> FeeStrategy : uses
    Ticket --> Vehicle : references
    Ticket --> Floor : references
    Ticket --> ParkingSpot : references
    FeeStrategy <|-- HourlyFeeStrategy
    FeeStrategy <|-- FlatFeeStrategy
```

| Class | Responsibility |
| --- | --- |
| `Vehicle` | Stores a plate and a type with a minimum spot size. |
| `ParkingSpot` | Stores capacity and occupancy. A spot fits a vehicle when its capacity meets or exceeds the vehicle's minimum size. |
| `Floor` | Owns the spot inventory. It scans, reserves, and releases spots under its mutex. |
| `Ticket` | Carries the entry time and references to the vehicle, spot, and owning floor. A null spot represents an empty or redeemed ticket. |
| `ParkingLot` | Searches floors in order, issues tickets, and coordinates checkout. |
| `FeeStrategy` | Computes the charge from a ticket and checkout time. A new pricing rule can implement this interface without changing parking or checkout. |

## 3. Reservation and checkout

- **Reserve under one lock.** A floor holds its mutex while selecting a compatible free spot and marking it occupied. Two arrivals cannot claim the same spot through this path. Equal-sized spots are selected in inventory order.
- **Release through the owning floor.** Checkout calculates the fee first, then releases the spot under the floor mutex and clears the supplied ticket's spot pointer. An empty ticket or a second checkout on the same ticket object returns zero.
- **Keep references valid.** Floors own fixed spot vectors, and the lot owns the floors. Use tickets while the lot and the referenced vehicles are alive. The injected fee strategy must remain alive while the lot uses it.

```mermaid
sequenceDiagram
    actor D as Driver
    participant L as ParkingLot
    participant F as Floor
    participant P as FeeStrategy
    D->>L: park(bike)
    loop Floors in order, until a spot is reserved
        L->>F: allocateSpot(bike)
        F-->>L: Reserved spot or null
    end
    alt Compatible spot reserved
        L-->>D: Ticket with entry time
        D->>L: unpark(ticket)
        L->>P: calculate(ticket, exitTime)
        P-->>L: Fee
        L->>F: releaseSpot(ticket.spot)
        L-->>D: Fee after clearing the ticket
    else No compatible spot available
        L-->>D: Empty ticket
    end
```

### Worked example

Assume the floor has capacities 1, 4, and 8 and the hourly rate is 50. The bike fits all three spots, and the allocator marks the size-1 spot occupied. At 61 elapsed minutes, the hourly strategy bills two hours, so checkout returns 100 and makes the spot available again. With a flat fee of 20, the same stay costs 20.

The hourly implementation truncates the elapsed duration to whole minutes before rounding those minutes up to hours. An immediate checkout under one minute costs zero, and a stay of 60 minutes and 30 seconds costs 50 at this rate.

## 4. Costs and trade-offs

Let $F$ be the number of floors and $S$ the total number of spots. Parking takes $O(F + S)$ time in the worst case and uses $O(1)$ auxiliary space. Checkout takes $O(1)$ time with either supplied strategy. These bounds exclude time spent waiting for a floor mutex. The lot stores $O(F + S)$ inventory, and each ticket takes $O(1)$ space.

The scan preserves larger spots on the selected floor and keeps the inventory simple. Floor order takes precedence over spot size across the lot. For larger inventories, maintaining free spots by size on each floor can shorten the time spent scanning under the lock.

The example uses a placeholder ticket ID and tracks redemption on the supplied ticket object. Supporting copied tickets, duplicate exit requests, or concurrent redemption would require unique IDs and a shared active-ticket registry that coordinates checkout with the spot release.

## 5. C++ implementation

```cpp
#include<cassert>
#include<mutex>
#include<chrono>
#include<memory>
#include<string>
#include<vector>
#include<climits>
#include<utility>

using namespace std;


enum class VehicleType{
    BIKE = 1, CAR = 4, BUS = 8
};

class Vehicle{
public:
    Vehicle(string plate, VehicleType t) : plate(plate), type(t) {}
    VehicleType getType()   const {return type;}
    const string &getPlate() const {return plate;}
private:
    string plate;
    VehicleType type;
};

class ParkingSpot{
public:
    ParkingSpot(int id, int size): id(id), size(size) {};
    bool canFit(const Vehicle &v) const{
        return size >= static_cast<int>(v.getType());
    }
    bool isFree()   const {return !occupied;}
    void assign()   {occupied = true;}
    void release()  {occupied = false;}
    int getId()     const {return id;}
    int getSize()   const {return size;}
private:
    int id;
    int size;
    bool occupied = false;
};

class Floor{
public:
    Floor(vector<ParkingSpot>&availableSpots){
        spots = availableSpots;
    }

    ParkingSpot* allocateSpot(const Vehicle &v){
        lock_guard<mutex> lock(mtx);
        ParkingSpot* ans = nullptr;
        int space = INT_MAX;
        // Choose the smallest compatible spot before releasing the floor lock.
        for(ParkingSpot &p : spots){
            if(p.isFree() && p.canFit(v)){
                if(p.getSize() < space){
                    space = p.getSize();
                    ans = &p;
                }
            }
        }
        if(ans != NULL){
            ans->assign();
        }
        return ans;
    }

    void releaseSpot(ParkingSpot* p){
        lock_guard<mutex>lock(mtx);
        p->release();
    }

private:
    vector<ParkingSpot>spots;
    mutex mtx;
};

class Ticket{
public:
    Ticket() = default;
    Ticket(string id, const Vehicle* v, ParkingSpot* p, Floor* f):
        id(id), vehicle(v), spot(p), floor(f), entryTime(chrono::system_clock::now()) {}
    string id;
    const Vehicle* vehicle = nullptr;
    ParkingSpot* spot = nullptr;
    Floor* floor = nullptr;
    chrono::system_clock::time_point entryTime;
};

class FeeStrategy{
public:
    virtual ~FeeStrategy() = default;
    virtual double calculate(const Ticket& t, chrono::system_clock::time_point exitTime) const = 0;
};

class HourlyFeeStrategy : public FeeStrategy{
public:
    HourlyFeeStrategy(double ratePerHour) : ratePerHour(ratePerHour){}

    double calculate(const Ticket& t, chrono::system_clock::time_point exitTime) const override {
        auto elapsed = exitTime - t.entryTime;
        long long minutes = chrono::duration_cast<chrono::minutes>(elapsed).count();
        long long hours = (minutes + 59) / 60;   // round up: 1 min -> 1 hour, 61 min -> 2 hours
        return hours * ratePerHour;
    }

private:
    double ratePerHour;
};

class FlatFeeStrategy : public FeeStrategy{
public:
    FlatFeeStrategy(double flatAmount): flatAmount(flatAmount) {}
    double calculate(const Ticket&, chrono::system_clock::time_point) const override {
        return flatAmount;
    }
private:
    double flatAmount;
};

class ParkingLot{
public:
    ParkingLot(vector<unique_ptr<Floor>> floors, FeeStrategy* feeStrategy):
        floors(std::move(floors)), feeStrategy(feeStrategy) {}
    Ticket park(Vehicle &v){
        for(const auto& floor : floors){
            // Stop at the first floor that can reserve a compatible spot.
            ParkingSpot * p = floor->allocateSpot(v);
            if(p){
                return Ticket("1", &v, p, floor.get());
            }
        }
        return Ticket();
    }

    double unpark(Ticket &t){
        // An empty or previously redeemed ticket has no spot to release.
        if(t.spot == nullptr)   return 0;
        auto exitTime = chrono::system_clock::now();
        double fee = feeStrategy->calculate(t, exitTime);
        // Serialize release with allocation on the same floor.
        t.floor->releaseSpot(t.spot);
        t.spot = nullptr;

        return fee;
    }
private:
    vector<unique_ptr<Floor>>floors;
    FeeStrategy* feeStrategy;
};

int main() {
    vector<ParkingSpot> spots = { ParkingSpot(1, 1), ParkingSpot(2, 4), ParkingSpot(3, 8) };
    vector<unique_ptr<Floor>> floors;
    floors.push_back(make_unique<Floor>(spots));

    HourlyFeeStrategy hourly(50);
    ParkingLot lot(std::move(floors), &hourly);

    Vehicle bike("MH01", VehicleType::BIKE);
    Ticket t = lot.park(bike);
    assert(t.spot != nullptr && t.spot->getSize() == 1);
    int bikeSpotId = t.spot->getId();
    assert(hourly.calculate(t, t.entryTime + chrono::minutes(61)) == 100);
    FlatFeeStrategy flat(20);
    assert(flat.calculate(t, t.entryTime + chrono::minutes(61)) == 20);

    Vehicle bus("MH02", VehicleType::BUS);
    Ticket busTicket = lot.park(bus);
    assert(busTicket.spot != nullptr && busTicket.spot->getSize() == 8);
    Vehicle secondBus("MH03", VehicleType::BUS);
    Ticket unavailable = lot.park(secondBus);
    assert(unavailable.spot == nullptr);
    assert(lot.unpark(unavailable) == 0);
    lot.unpark(busTicket);

    lot.unpark(t);
    assert(t.spot == nullptr);
    assert(lot.unpark(t) == 0);
    Ticket next = lot.park(bike);
    assert(next.spot != nullptr && next.spot->getId() == bikeSpotId);
    lot.unpark(next);
}
```

The assertions check smallest-fit allocation, both pricing rules, a full bus inventory, repeat checkout on the same ticket object, and reuse of the released spot.
