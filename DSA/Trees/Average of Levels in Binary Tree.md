**Question**: [Average of Levels in Binary Tree](https://leetcode.com/problems/average-of-levels-in-binary-tree/)

**Approach**:

- Start a breadth-first traversal by putting the root in a queue. The problem guarantees a nonempty tree.
- At the start of each level, save the queue size as `levelSize`. Pop exactly that many nodes and enqueue their non-null children. When the loop ends, the queue contains exactly the next level.
- Accumulate values in a `long long` because a level's sum can exceed the 32-bit range. Cast the sum to `double` before dividing by `levelSize` so averages such as `14.5` retain their fractional part.
- Append one average per level, from the root downward.

TC: $O(n)$ time, where $n$ is the number of nodes. Each node is enqueued and dequeued once.

SC: $O(w)$ auxiliary space, where $w$ is the maximum number of nodes on any level. The queue holds nodes from at most two adjacent levels. The result uses $O(h)$ output space for $h$ levels.

**Code**:
```cpp
/**
 * Definition for a binary tree node.
 * struct TreeNode {
 *     int val;
 *     TreeNode *left;
 *     TreeNode *right;
 *     TreeNode() : val(0), left(nullptr), right(nullptr) {}
 *     TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
 *     TreeNode(int x, TreeNode *left, TreeNode *right) : val(x), left(left), right(right) {}
 * };
 */
class Solution {
public:
    vector<double> averageOfLevels(TreeNode* root) {
        vector<vector<int>>levelOrder;
        queue<TreeNode*>q;
        q.push(root);
        vector<double>ans;
        while(!q.empty()){
            // Only these nodes belong to the current level. Their children stay queued for the next pass.
            int levelSize = q.size();
            // A level can contain several values near the 32-bit limits.
            long long sum = 0;

            for(int i = 0 ; i < levelSize ; i++){
                TreeNode* t = q.front();
                q.pop();
                sum += t->val;

                if(t->left) q.push(t->left);
                if(t->right) q.push(t->right);
            }
            // Convert before dividing to preserve fractional averages.
            ans.push_back(static_cast<double>(sum) / levelSize);
        }
        return ans;
    }
};
```
