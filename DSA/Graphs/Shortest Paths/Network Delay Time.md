**Question**: [Network Delay Time](https://leetcode.com/problems/network-delay-time/)

**Approach**:
- Build a weighted adjacency list with an outgoing edge from `u` to `v` for each `[u, v, w]`.
- Run Dijkstra's algorithm from `k`. Set `dis[k]` to `0` and initialize all other distances to `INT_MAX`. The min-heap processes the smallest candidate arrival time first. With nonnegative edge weights, the first current entry popped for a node gives its shortest arrival time.
- Skip stale heap entries whose time differs from `dis[node]`. For each outgoing edge, update the neighbor's distance and push a new heap entry only if the candidate time is strictly smaller.
- Take the maximum distance over nodes `1` through `n`, since the last node to receive the signal determines the delay. If the maximum is `INT_MAX`, some node is unreachable, so return `-1`.

TC: `O(V + E log(E + 1))` with average-case hash map operations, where $V$ is the number of nodes and $E$ is the number of directed edges. Each edge can cause at most one heap insertion, and the final scan takes `O(V)`.

SC: `O(V + E)` for the adjacency list, distance array, and heap. The heap can hold `O(E)` entries because an improved distance leaves the previous entry in the heap until it is popped.

**Code**:
```cpp
class Solution {
public:

    int networkDelayTime(vector<vector<int>>& times, int n, int k) {
        unordered_map<int, vector<pair<int, int>>>ump; // source -> {destination, edge weight}
        for(const vector<int>&x : times){
            int u = x[0], v = x[1], w = x[2];
            ump[u].push_back({v, w});
        }
        using State = pair<int, int>;
        priority_queue<State, vector<State>, greater<State>>pq; // {Total time, node}
        vector<int>dis(n+1, INT_MAX); // nodes are numbered from 1 to n
        dis[k] = 0;
        pq.push({0, k}); // The signal starts at k at time zero.

        while(!pq.empty()){
            auto [time, node] = pq.top();
            pq.pop();

            // A shorter route was queued after this entry was inserted.
            if(time != dis[node])   continue;

            for(const auto &[nxt, weight] : ump[node]){
                int cand = time + weight;
                // Queue only strict improvements to the best known arrival time.
                if(cand < dis[nxt]){
                    dis[nxt] = cand;
                    pq.push({cand, nxt});
                }
            }
        }
        // Skip the unused index 0. Any unreachable node makes the maximum INT_MAX.
        int delay = *max_element(dis.begin()+1, dis.end());
        return delay == INT_MAX ? -1 : delay;
    }
};
```
