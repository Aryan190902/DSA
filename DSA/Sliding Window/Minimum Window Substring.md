**Question**: [Minimum Window Substring](https://leetcode.com/problems/minimum-window-substring/)

**Approach**:
- Use a sliding window `[i, j]` over `s`. Track the frequency needed for each character in `t` and its current frequency in the window. Repeated characters in `t` increase that character's required count.
- Let `required` count the distinct characters in `t`, and let `formed` count how many meet their required frequency. Expanding the window increases `formed` only when a character first reaches its quota.
- While `formed == required`, record the current window if it is shorter than the best one, then advance the left boundary. If the outgoing character was exactly at its quota, removing it makes the window invalid. Once invalid, shrinking further cannot restore a missing character, so resume expanding on the right.
- Return the recorded substring, or an empty string if no valid window was found.

TC: $O(|s| + |t|)$ because each pointer advances at most $|s|$ times and building the requirements takes $O(|t|)$. Copying the result also takes at most $O(|s|)$.

SC: $O(1)$ auxiliary space for the fixed-size counters and indices, excluding the by-value parameter copies and the returned substring.

**Code**:
```cpp
class Solution {
public:
    string minWindow(string s, string t) {
        int n = s.size();
        // With ASCII letters, c - 'A' ranges from 0 to 57, including the gap between cases.
        vector<int> need(60, 0), have(60, 0);
        // Count distinct target characters and the quotas currently met.
        int required = 0, formed = 0;

        for (char c : t) {
            need[c - 'A']++;
            if (need[c - 'A'] == 1) required++; // Count each target character once.
        }

        int i = 0;
        int bestLen = INT_MAX, bestStart = 0;

        for (int j = 0; j < n; j++) {
            int idx = s[j] - 'A';
            have[idx]++;
            // Extra copies leave an already satisfied quota unchanged.
            if (have[idx] == need[idx]) formed++;

            while (formed == required) {
                // Save this valid window before removing a potentially required copy.
                if (j - i + 1 < bestLen) {
                    bestLen = j - i + 1;
                    bestStart = i;
                }
                int x = s[i] - 'A';
                // A count exactly at its quota will fall below it after removal.
                if (have[x] == need[x]) formed--;
                have[x]--;
                i++;
            }
        }
        return bestLen == INT_MAX ? "" : s.substr(bestStart, bestLen);
    }
};
```
