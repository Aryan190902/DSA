**Question**: [Gas Station](https://leetcode.com/problems/gas-station/)

**Approach**:

- Scan the stations once. At station `i`, the net fuel change is `gas[i] - cost[i]`. Track `tank` from the current candidate `start` and `tot` across the entire route.
- If `tank` becomes negative at station `i`, every start from `start` through `i` also fails. Starting later would skip a segment whose net fuel was nonnegative, leaving at most the same amount of fuel for the leg out of `i`. Reset the tank and try `i + 1`.
- After the scan, `start` follows a minimum prefix sum of net fuel. The fuel stays nonnegative from there to the end of the array. After wrapping, the tank equals `tot` plus the difference between the current prefix sum and that minimum. That difference is nonnegative, so the circuit succeeds whenever `tot >= 0`. A negative total makes the circuit impossible from any start.

TC: $O(n)$ time for one pass over the stations.

SC: $O(1)$ auxiliary space.

**Code**:
```cpp
class Solution {
public:
    int canCompleteCircuit(vector<int>& gas, vector<int>& cost) {
        int tot = 0, tank = 0, start = 0;
        int n = gas.size();
        for(int i = 0 ; i < n ; i++){
            int diff = gas[i] - cost[i];
            // Track fuel from the candidate separately from the full route balance.
            tank += diff;
            tot += diff;
            if(tank < 0){
                // Every candidate through i fails, so restart at the next station.
                tank = 0;
                start = i+1;
            }
        }
        // The candidate can complete the wraparound if the whole route has enough fuel.
        return tot >= 0 ? start : -1;
    }
};
```
