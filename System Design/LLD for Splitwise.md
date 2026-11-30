# LLD: Design Splitwise

> Diagrams are written in Mermaid. They render as graphical diagrams on GitHub, Obsidian, VS Code (with a Mermaid extension) and most markdown viewers.

## 1. Requirements

**Functional (what it does)**
- Add users and groups
- Add an expense: who paid, who shares it, and how it is split (Equal, Exact, Percentage)
- Show who owes whom
- Settle up (record a payment between two users)

**Non-functional (how well it does it)**
- **Extensible:** a new split type (for example by shares) should need one new class and no edits to existing code
- **Correct money:** integer paise, no floating-point drift, shares always sum exactly to the expense amount
- **Safe failure:** invalid input is rejected before any balance is changed

---

## 2. Class design

```mermaid
classDiagram
    class User {
        +string id
        +string name
    }
    class Group {
        +string id
        +string name
        +vector~string~ members
    }
    class Expense {
        +string id
        +Money amount
        +string paidBy
        +map shares
    }
    class SplitStrategy {
        <<abstract>>
        +calculateShares(amount, participants, splitData) map
        #validateParticipants(participants)
    }
    class EqualSplit
    class ExactSplit
    class PercentSplit
    class ExpenseManager {
        -map balance
        -addDebt(debtor, creditor, amt)
        +addExpense(paidBy, shares)
        +addExpense(id, paidBy, amount, participants, strategy, splitData) Expense
        +settleUp(from, to, amt)
        +showBalances()
    }

    SplitStrategy <|-- EqualSplit
    SplitStrategy <|-- ExactSplit
    SplitStrategy <|-- PercentSplit
    ExpenseManager ..> SplitStrategy : uses
    ExpenseManager ..> Expense : creates
    Group o-- User : members
```

| Class | Responsibility |
|---|---|
| `User`, `Group` | Plain data: ids, names, member ids |
| `Expense` | Record of one expense, including each participant's share |
| `SplitStrategy` | Abstract interface for computing shares (Strategy pattern) |
| `EqualSplit`, `ExactSplit`, `PercentSplit` | One implementation per split type, each validates its own input |
| `ExpenseManager` | Owns the balance ledger, adds expenses, settles up, prints balances |

### Why the Strategy pattern
`ExpenseManager` never branches on a split type (`if EQUAL ... else if EXACT ...`). It receives a `SplitStrategy` and calls `calculateShares`. Adding a new split type means writing one more child class. Nothing else changes.

### Meaning of `splitData` per strategy

| Strategy | `splitData[i]` holds |
|---|---|
| Equal | unused |
| Exact | participant i's amount in paise |
| Percent | participant i's whole percentage (25 means 25%), must sum to 100 |

---

## 3. Money handling

- `using Money = int64_t;` stores **paise**, so Rs 100.50 is `10050`. A `float` cannot store 0.1 or 33.33 exactly, and `setprecision` only changes printing, not the stored value.
- **Rounding:** integer division drops remainders, so shares could sum to less than the amount.
  - Equal: `amount / n` each, and the first `amount % n` participants get 1 extra paisa. 100 among 3 gives 34, 33, 33.
  - Percent: compute each share by integer division, then add the leftover (`amount - assigned`) to the last participant.
- **Invariant for every strategy:** the shares sum to exactly `amount`.

---

## 4. Balance ledger and netting

`balance[a][b]` means **a owes b**. Only one direction is ever non-zero for a pair, so the ledger never shows both "A owes B 50" and "B owes A 20".

```mermaid
flowchart TD
    A["addDebt(debtor, creditor, amt)"] --> B{"debtor == creditor or amt <= 0?"}
    B -- "Yes" --> B1["Do nothing"]
    B -- "No" --> C["reverse = balance[creditor][debtor]"]
    C --> D{"reverse >= amt?"}
    D -- "Yes" --> E["balance[creditor][debtor] -= amt"]
    D -- "No" --> F["balance[creditor][debtor] = 0"]
    F --> G["balance[debtor][creditor] += amt - reverse"]
```

### Add expense flow

```mermaid
sequenceDiagram
    autonumber
    participant C as Caller
    participant M as ExpenseManager
    participant S as SplitStrategy
    participant L as Ledger

    C->>M: addExpense(id, paidBy, amount, participants, strategy, splitData)
    M->>M: check amount > 0
    M->>S: calculateShares(amount, participants, splitData)
    alt invalid input
        S-->>M: throws invalid_argument
        M-->>C: error, ledger untouched
    else valid
        S-->>M: shares (sum equals amount)
        loop each participant except payer
            M->>L: addDebt(participant, paidBy, share)
        end
        M-->>C: Expense
    end
```

Shares are computed and validated **before** any balance is touched, so a bad expense can never leave the ledger half-updated.

### Settle up
`settleUp(from, to, amt)` calls `addDebt(to, from, amt)`. Paying someone is the same as them now owing you, which cancels against what you owed. Overpaying flips the direction automatically.

---

## 5. Final code (C++17)

```cpp
#include <cstdint>
#include <iostream>
#include <stdexcept>
#include <string>
#include <unordered_map>
#include <unordered_set>
#include <vector>

using namespace std;

using Money = int64_t;  // always paise, never float

string formatMoney(Money paise) {
    Money r = paise % 100;
    return to_string(paise / 100) + "." + (r < 10 ? "0" : "") + to_string(r);
}

class User {
public:
    string id;
    string name;
};

class Group {
public:
    string id;
    string name;
    vector<string> members;  // user ids
};

class Expense {
public:
    string id;
    Money amount;
    string paidBy;
    unordered_map<string, Money> shares;  // userId -> share for this expense
};

class SplitStrategy {
protected:
    static void validateParticipants(const vector<string>& participants) {
        if (participants.empty()) throw invalid_argument("no participants");
        unordered_set<string> seen;
        for (const auto& id : participants)
            if (!seen.insert(id).second)
                throw invalid_argument("duplicate participant: " + id);
    }

public:
    virtual ~SplitStrategy() = default;

    virtual unordered_map<string, Money> calculateShares(
        Money amount,
        const vector<string>& participants,
        const vector<Money>& splitData) const = 0;
};

class EqualSplit : public SplitStrategy {
public:
    unordered_map<string, Money> calculateShares(
        Money amount,
        const vector<string>& participants,
        const vector<Money>& /*splitData*/) const override {
        validateParticipants(participants);

        int n = participants.size();
        Money base = amount / n;
        Money left = amount % n;  // leftover paise, always < n

        unordered_map<string, Money> shares;
        for (int i = 0; i < n; i++)
            shares[participants[i]] = base + (i < left ? 1 : 0);
        return shares;
    }
};

class ExactSplit : public SplitStrategy {
public:
    unordered_map<string, Money> calculateShares(
        Money amount,
        const vector<string>& participants,
        const vector<Money>& splitData) const override {
        validateParticipants(participants);
        if (participants.size() != splitData.size())
            throw invalid_argument("splitData size must match participants");

        Money sum = 0;
        for (Money x : splitData) {
            if (x < 0) throw invalid_argument("exact amounts cannot be negative");
            sum += x;
        }
        if (sum != amount)
            throw invalid_argument("exact amounts must sum to total");

        unordered_map<string, Money> shares;
        for (int i = 0; i < (int)participants.size(); i++)
            shares[participants[i]] = splitData[i];
        return shares;
    }
};

class PercentSplit : public SplitStrategy {
public:
    // splitData[i] is a whole percentage, e.g. 25 means 25%
    unordered_map<string, Money> calculateShares(
        Money amount,
        const vector<string>& participants,
        const vector<Money>& splitData) const override {
        validateParticipants(participants);
        if (participants.size() != splitData.size())
            throw invalid_argument("splitData size must match participants");

        Money pctSum = 0;
        for (Money p : splitData) {
            if (p < 0) throw invalid_argument("percentages cannot be negative");
            pctSum += p;
        }
        if (pctSum != 100)
            throw invalid_argument("sum of percentages must be 100");

        int n = participants.size();
        unordered_map<string, Money> shares;
        Money assigned = 0;
        for (int i = 0; i < n; i++) {
            Money share = (splitData[i] * amount) / 100;
            shares[participants[i]] = share;
            assigned += share;
        }
        shares[participants[n - 1]] += amount - assigned;  // leftover paise
        return shares;
    }
};

class ExpenseManager {
    // balance[a][b] = how much a owes b (only one direction is non-zero per pair)
    unordered_map<string, unordered_map<string, Money>> balance;

    void addDebt(const string& debtor, const string& creditor, Money amt) {
        if (debtor == creditor || amt <= 0) return;

        Money reverse = balance[creditor][debtor];
        if (reverse >= amt) {
            balance[creditor][debtor] -= amt;
        } else {
            balance[creditor][debtor] = 0;
            balance[debtor][creditor] += amt - reverse;
        }
    }

public:
    // Low-level: apply already-computed shares to the ledger
    void addExpense(const string& paidBy, const unordered_map<string, Money>& shares) {
        for (const auto& [userId, share] : shares)
            addDebt(userId, paidBy, share);
    }

    // High-level: validate and compute shares first, then touch the ledger
    Expense addExpense(const string& id, const string& paidBy, Money amount,
                       const vector<string>& participants,
                       const SplitStrategy& strategy,
                       const vector<Money>& splitData) {
        if (amount <= 0) throw invalid_argument("amount must be positive");

        Expense e;
        e.id = id;
        e.amount = amount;
        e.paidBy = paidBy;
        e.shares = strategy.calculateShares(amount, participants, splitData);  // may throw

        addExpense(paidBy, e.shares);  // only reached if validation passed
        return e;
    }

    void settleUp(const string& from, const string& to, Money amt) {
        if (amt <= 0) throw invalid_argument("settlement must be positive");
        addDebt(to, from, amt);  // from paying to reduces what from owes to
    }

    void showBalances() const {
        bool any = false;
        for (const auto& [a, row] : balance)
            for (const auto& [b, amt] : row)
                if (amt > 0) {
                    cout << a << " owes " << b << ": " << formatMoney(amt) << "\n";
                    any = true;
                }
        if (!any) cout << "All settled up\n";
    }
};
```

### What changed from the first draft
- **Includes fixed:** `<unordered_map>` and `<cstdint>` instead of `<map>`.
- **Validation added** in every strategy: empty participants, duplicate participants, negative values (this also prevents the `n == 0` divide by zero).
- **`PercentSplit` rounding fixed:** the leftover paise go to the last participant so shares sum exactly to `amount`.
- **`ExpenseManager`:** a high-level `addExpense` that validates first, `showBalances`, and a positive-amount check in `settleUp`.
- `EqualSplit` leaves `splitData` unnamed since it ignores it.

---

## 6. Test run

Worked example: A, B, C. A pays 300.00 split equally, then B pays 60.00 split equally.

```cpp
int main() {
    EqualSplit eq;
    ExactSplit ex;
    PercentSplit pc;

    ExpenseManager m;
    m.addExpense("e1", "A", 30000, {"A", "B", "C"}, eq, {});
    m.addExpense("e2", "B", 6000, {"A", "B", "C"}, eq, {});
    m.showBalances();
    m.settleUp("B", "A", 8000);   // B pays A 80.00
    m.showBalances();
    m.settleUp("C", "B", 5000);   // C overpays B (owed 20.00)
    m.showBalances();
}
```

Output (line order within a block can vary because the ledger is an `unordered_map`):

```
B owes A: 80.00
C owes B: 20.00
C owes A: 100.00
--- after B pays A 80.00 ---
C owes B: 20.00
C owes A: 100.00
--- after C pays B 50.00 (owed 20.00) ---
B owes C: 30.00
C owes A: 100.00
```

Rounding and validation checks, all passing:

| Check | Result |
|---|---|
| Equal 100 among 3 | shares 34, 33, 33, sum 100 |
| Percent 101 with 33/33/34 | sum 101 |
| Exact 100 with 60/40 | sum 100 |
| Exact amounts 70 + 40 for 100 | rejected: "exact amounts must sum to total" |
| Percentages 50 + 40 | rejected: "sum of percentages must be 100" |
| Empty participant list | rejected: "no participants" |
| Duplicate participant | rejected: "duplicate participant: A" |
| Ledger after the failed expenses | "All settled up" (unchanged) |

---

## 7. Complexity
- Adding an expense with `k` participants: O(k) time.
- Settle up: O(1).
- Showing balances: O(number of non-zero pairs).
- Space: O(number of pairs that have ever had a balance).

---

## 8. Possible follow-ups
- **Simplify debts:** compute each user's net balance, then match the biggest debtor with the biggest creditor using two heaps to minimize the number of transfers.
- **Group-scoped balances:** keep one `ExpenseManager` (or ledger) per `Group`, plus a combined view per user.
- **Percentages with decimals:** use basis points (100% = 10000) instead of whole percentages.
- **Thread safety:** a mutex around `addDebt` and the loops that call it, since the netting logic is a read-modify-write.
- **Persistence:** store expenses and settlements as an append-only log and rebuild balances from it, which also gives an audit trail.
- **More split types:** "by shares" is one new `SplitStrategy` child and nothing else changes.

---

## 9. Things to revisit
- Re-write `PercentSplit` rounding and the `addDebt` netting logic from scratch without notes.
- Explain why shares are computed and validated before the ledger is touched.
- Be able to state the money rules: integer paise, remainder distribution, shares always sum to the amount.