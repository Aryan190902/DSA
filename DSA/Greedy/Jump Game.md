**Question**: [Jump Game](https://leetcode.com/problems/jump-game/)

**Approach 1: Memoized DFS**

- From each index, try every positive jump up to its maximum length, in increasing order. Reaching the last index ends the search successfully. Trying shorter jumps first ensures the search reaches the last index before it can try a position beyond it.
- Cache failed positions so later paths can skip them. A successful child ends the entire search because its path also works from every caller on the recursion stack.

TC: $O(n^2)$ time. Each failed position is explored once and can try up to $O(n)$ destinations.

SC: $O(n)$ auxiliary space for the memo table and recursion stack.

**Code**:
```cpp
class Solution {
public:

    // Check whether the last index is reachable from idx.
    bool solve(vector<int>&v, int idx, vector<int>&dp){
        if(idx >= v.size() - 1) return true;
        // Skip positions that an earlier path already evaluated.
        if(dp[idx] != -1)   return dp[idx];
        int jump = v[idx];
        // Try shorter jumps first so we consider the last index before any overshoot.
        for(int i = 1 ; i <= jump ; i++){
            dp[idx+i] = solve(v, idx+i, dp);
            if(dp[idx+i]) return true;
        }
        return dp[idx] = false;
    }

    bool canJump(vector<int>& nums) {
        int n = nums.size();
        vector<int>dp(n+1, -1);
        return solve(nums, 0, dp);
    }
};
```

**Approach 2: Iterative DFS**

- Keep candidate positions on a stack and mark each position visited when it is popped. If a reachable position can jump to or past the final index, it can choose a jump that lands exactly there.
- The stack holds indices in increasing order from bottom to top. When an index is popped, every pending index is smaller, and every new jump goes forward. Pushing destinations in increasing order preserves this invariant and prevents duplicate pending entries.

TC: $O(n^2)$ worst-case time. Each index is popped at most once and can scan up to $O(n)$ destinations.

SC: $O(n)$ auxiliary space for the stack and visited array.

**Code**:
```cpp
class Solution {
public:
    bool canJump(vector<int>& nums) {
        stack<pair<int, int>>st;
        st.push({0, nums[0]});
        int n = nums.size();
        vector<int>vis(n, 0);
        while(!st.empty()){
            pair<int, int>p = st.top();
            st.pop();
            int idx = p.first, val = p.second;
            // Pending indices are smaller than idx, and every new jump goes forward.
            vis[idx] = 1;
            if(idx == n-1)  return true;
            for(int i = idx+1 ; i <= idx+val ; i++){
                // A shorter jump can land on the last index, so stop before indexing.
                if(i >= n-1)  return true;
                if(!vis[i])
                    st.push({i, nums[i]});
            }
        }
        return false;
    }
};
```

**Approach 3: Greedy**

- Track `far`, the farthest index reachable from the positions scanned so far. Since each position allows any shorter jump, all indices up to `far` are reachable.
- If the next index exceeds `far`, no reachable position can cross that gap. Otherwise, use the current position to extend `far` and return success as soon as it covers the last index.

TC: $O(n)$ time.

SC: $O(1)$ auxiliary space.

**Code**:
```cpp
class Solution {
public:
    bool canJump(vector<int>& nums) {
        int n = nums.size();
        int far = 0;
        for (int i = 0; i < n; i++) {
            if (i > far) return false;        // gap: index i is unreachable
            // A reachable index can extend the reachable prefix through its longest jump.
            far = max(far, i + nums[i]);
            if (far >= n - 1) return true;
        }
        return true;
    }
};
```
