**Question**: [Partition Equal Subset Sum](https://leetcode.com/problems/partition-equal-subset-sum/)

An odd total rules out an equal partition. For an even total, let $T$ be half the sum and $n$ be the number of elements. If a subset sums to $T$, the remaining elements also sum to $T$.

**Approach 1: Top-down memoization**
- Use `solve(idx, t)` to check whether elements from `idx` onward can form the remaining sum `t`.
- A remaining sum of zero succeeds. If all elements are exhausted while a positive sum remains, the state fails.
- Try taking the current element if it fits, and try skipping it. Both branches advance the index, so each element can be used at most once. Cache the result for each pair of index and remaining sum.

TC: $O(nT)$, including initialization of the memo table.

SC: $O(nT)$ for the memo table plus $O(n)$ for the recursion stack.

**Code**:
```cpp
class Solution {
public:

    // Check whether the suffix starting at idx can form the remaining sum t.
    bool solve(vector<int>&v, int idx, int t, vector<vector<int>>&dp){
        // Check success first because the last element may complete the sum.
        if(t == 0)  return true;
        if(idx == v.size()) return false;
        // A value of -1 means this state has yet to be computed.
        if(dp[idx][t] != -1)    return dp[idx][t];
        // Both choices move past the current element so it can be used only once.
        bool pick = false;
        if(v[idx] <= t)
            pick = solve(v, idx+1, t-v[idx], dp);
        bool notPick = solve(v, idx+1, t, dp);

        return dp[idx][t] = pick || notPick;
    }

    bool canPartition(vector<int>& nums) {
        int tot = accumulate(nums.begin(), nums.end(), 0);
        if(tot%2)   return false;
        int target = tot/2;
        int n = nums.size();
        vector<vector<int>>dp(n, vector<int>(target+1, -1));
        bool ans = solve(nums, 0, target, dp);
        return ans;
    }
};
```

**Approach 2: Bottom-up tabulation**
- Let `dp[i][j]` indicate whether a subset of the first `i` elements sums to `j`. The empty subset makes sum zero possible in every row.
- For each sum, either carry it forward from the previous row or take the current element and look for the remaining sum in the previous row. Using the previous row for both choices prevents reusing the current element.
- Return `dp[n][target]` after processing all elements.

TC: $O(nT)$.

SC: $O(nT)$ for the DP table.

**Code**:
```cpp
class Solution {
public:
    bool canPartition(vector<int>& nums) {
        int tot = accumulate(nums.begin(), nums.end(), 0);
        if (tot % 2) return false;
        int target = tot / 2;
        int n = nums.size();

        // Row i describes sums reachable using the first i elements.
        vector<vector<bool>> dp(n + 1, vector<bool>(target + 1, false));

        // sum 0 is always achievable (empty subset)
        for (int i = 0; i <= n; i++) dp[i][0] = true;

        for (int i = 1; i <= n; i++) {
            for (int j = 1; j <= target; j++) {
                // Read the previous row so either choice uses nums[i - 1] at most once.
                bool notPick = dp[i - 1][j];
                bool pick = false;
                if (nums[i - 1] <= j)
                    pick = dp[i - 1][j - nums[i - 1]];
                dp[i][j] = pick || notPick;
            }
        }
        return dp[n][target];
    }
};
```

**Approach 3: Space-optimized tabulation**
- Keep one array where `dp[j]` records whether the elements processed so far can form sum `j`. Start with only sum zero reachable.
- For each element, update sums from `target` down to the element's value. The smaller sum `j - num` still reflects the state before processing `num`, so the update cannot use this element twice.
- Return whether the target is reachable after all updates.

TC: $O(nT)$ in the worst case.

SC: $O(T)$ for the one-dimensional DP array.

**Code**:
```cpp
class Solution {
public:
    bool canPartition(vector<int>& nums) {
        int tot = accumulate(nums.begin(), nums.end(), 0);
        if (tot % 2) return false;
        int target = tot / 2;

        vector<bool> dp(target + 1, false);
        dp[0] = true; // The empty subset makes sum zero reachable.

        for (int num : nums) {
            // Descending order keeps dp[j - num] from the previous iteration over nums.
            for (int j = target; j >= num; j--) {
                dp[j] = dp[j] || dp[j - num];
            }
        }
        return dp[target];
    }
};
```
