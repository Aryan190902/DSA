**Question**: [Longest Increasing Subsequence](https://leetcode.com/problems/longest-increasing-subsequence/)

Let $n$ be the number of elements. A subsequence keeps the original order and can skip elements. Each chosen value must be strictly larger than the previous one.

**Approach 1: Top-down memoization**
- At index `idx`, compute the maximum number of elements that can still be picked given the previous pick. Encode its index as `prev - 1`, reserving `prev = 0` for the empty subsequence.
- Either skip the current element or take it if there was no previous pick or its value is strictly larger. Cache the better result for each pair `(idx, prev)`.

TC: $O(n^2)$ for initializing the table and evaluating up to $O(n^2)$ states.

SC: $O(n^2)$ for the memo table plus $O(n)$ for the recursion stack.

**Code**:
```cpp
class Solution {
public:
    // Return the best length that can still be added from idx onward.
    int solve(vector<int>& v, int idx, int prev, vector<vector<int>>& dp) {
        // prev = index of last picked element + 1 (0 means none)
        if (idx == v.size()) return 0;
        if (dp[idx][prev] != -1) return dp[idx][prev];

        int notPick = solve(v, idx + 1, prev, dp);
        int pick = 0;
        // A pick makes idx the new previous index, stored as idx + 1.
        if (prev == 0 || v[prev - 1] < v[idx])
            pick = 1 + solve(v, idx + 1, idx + 1, dp);

        return dp[idx][prev] = max(pick, notPick);
    }

    int lengthOfLIS(vector<int>& nums) {
        int n = nums.size();
        vector<vector<int>> dp(n, vector<int>(n + 1, -1));
        return solve(nums, 0, 0, dp);
    }
};
```

**Approach 2: Bottom-up tabulation**
- Let `dp[i]` be the longest increasing subsequence ending at index `i`. Start every entry at 1 because a single element is a valid subsequence.
- For every earlier index `j` with `nums[j] < nums[i]`, try extending the best subsequence ending at `j` by appending `nums[i]`.
- Track the maximum across all endpoints, since an optimal subsequence can end anywhere.

TC: $O(n^2)$ because each index checks all earlier indices.

SC: $O(n)$ for the DP array.

**Code**:
```cpp
class Solution {
public:
    int lengthOfLIS(vector<int>& nums) {
        int n = nums.size(), best = 1;
        vector<int> dp(n, 1); // Each element can form a subsequence by itself.
        for (int i = 1; i < n; i++) {
            for (int j = 0; j < i; j++) {
                // Only a strictly smaller value can precede nums[i].
                if (nums[j] < nums[i])
                    dp[i] = max(dp[i], dp[j] + 1);
            }
            best = max(best, dp[i]);
        }
        return best;
    }
};
```

**Approach 3: Binary search on minimum tails**
- After processing each prefix, `tails[k]` stores the smallest possible ending value of an increasing subsequence of length `k + 1`. These minimum tails are strictly increasing, so binary search applies.
- Use `lower_bound` to find the first tail greater than or equal to the current value. All earlier tails are strictly smaller, so the current value can extend a subsequence ending at the immediately preceding tail, or start a length-one subsequence at the first position.
- Append if every tail is smaller. Otherwise, replace the tail at the found position with the current value, keeping the same length available with an ending value that is at least as easy to extend. An equal value replaces a tail at the same position and never increases the length.
- Return the number of stored lengths. The tails are tracked independently and their values may come from different subsequences.

TC: $O(n \log n)$ in the worst case for one binary search per element.

SC: $O(n)$ in the worst case for the tails array.

**Code**:
```cpp
class Solution {
public:
    int lengthOfLIS(vector<int>& nums) {
        vector<int> tails; // Minimum last value for each attainable length.
        for (int x : nums) {
            // The first tail >= x keeps equal values from extending the length.
            auto it = lower_bound(tails.begin(), tails.end(), x);
            if (it == tails.end()) tails.push_back(x);  // Every stored tail is smaller than x.
            else *it = x;                               // Keep this length with a tail no larger than before.
        }
        return tails.size();
    }
};
```
