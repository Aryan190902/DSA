**Question**: [Binary Tree Maximum Path Sum](https://leetcode.com/problems/binary-tree-maximum-path-sum/)

**Approach**:
- Use post-order DFS to compute the best downward path starting at each node. Treat a missing child or a negative child gain as zero, since taking that branch is optional.
- Every path has a unique highest node. At each node, consider the path formed by its value and the best gains from both children. Update `ans` with this candidate, so paths entirely below the root are considered as well.
- Return the node's value plus the larger child gain. A path extended through the parent can use only one child branch, since using both would require three edges at the current node.
- Initialize `ans` to `INT_MIN` so the best single node can win in an all-negative tree.

TC: $O(n)$, where $n$ is the number of nodes. Each node is processed once.

SC: $O(h)$ auxiliary space for the recursion stack, where $h$ is the tree height. A skewed tree can use $O(n)$ space.

**Code**:
```cpp
class Solution {
public:
    int ans = INT_MIN; // A non-empty path can have a negative sum.

    // Return the maximum sum of a downward path starting at root.
    int solve(TreeNode* root){
        if(!root)   return 0; // A missing child contributes no gain.

        // Skip a child branch if it would lower the path sum.
        int l = max(0, solve(root->left));
        int r = max(0, solve(root->right));

        // A complete path with root as its highest node can use both child branches.
        ans = max(ans, root->val + l + r);

        // To extend the path through the parent, keep at most one child branch.
        return root->val + max(l, r);
    }

    int maxPathSum(TreeNode* root) {
        solve(root);
        return ans;
    }
};
```
