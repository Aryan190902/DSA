**Question**: [Number of 1 Bits](https://leetcode.com/problems/number-of-1-bits/)

**Approach**:

- Read the binary digits from right to left. For the current value of `n`, `n % 2` gives the least significant bit, so adding it to `ans` counts that bit if it is set.
- Integer division by 2 discards the bit just processed. After each iteration, `ans` counts the set bits already removed and `n` contains the remaining bits.
- When `n` reaches zero, every bit from the original input has been processed, so return `ans`.

TC: $O(\log n)$ for one iteration per binary digit of the original input, with at most 31 iterations under the given constraints.

SC: $O(1)$ auxiliary space.

**Code**:
```cpp
class Solution {
public:
    int hammingWeight(int n) {
        int ans = 0;
        while(n > 0){
            // Count the lowest bit, then discard it to expose the next one.
            ans += n%2;
            n /= 2;
        }
        return ans;
    }
};
```
