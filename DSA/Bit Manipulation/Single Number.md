**Question**: [Single Number](https://leetcode.com/problems/single-number/)

**Approach**:

- Start with the first element of the nonempty array and XOR it with each remaining element. After processing index `i`, `ans` holds the XOR of `nums[0]` through `nums[i]`.
- XOR is associative and commutative, so equal values cancel even when they are far apart. Each duplicate pair contributes zero because $x \oplus x = 0$, and $x \oplus 0 = x$, so the final XOR is the value that appears once.
- With one element, the loop is skipped and the initial value is returned.

TC: $O(n)$ for one pass over the array.

SC: $O(1)$ auxiliary space for the accumulator and loop index.

**Code**:
```cpp
class Solution {
public:

    int singleNumber(vector<int>& nums) {
        // The input is nonempty, so the first element seeds the running XOR.
        int ans = nums[0];
        for(int i = 1 ; i < nums.size() ; i++){
            // Equal values cancel in the running XOR even when they are apart.
            ans = ans ^ nums[i];
        }
        return ans;
    }
};
```
