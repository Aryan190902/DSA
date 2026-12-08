**Question**: [Serialize and Deserialize Binary Tree](https://leetcode.com/problems/serialize-and-deserialize-binary-tree/)

**Approach**:
- Serialize in preorder (root, left, right). Append a comma after each value and write `#,` for every missing child. The null markers preserve the tree's shape even when values repeat.
- Deserialize with a shared cursor. Read one comma-delimited token and advance the cursor. A `#` completes an empty subtree. A number creates a node, then the next two recursive calls consume its left and right subtrees in that order.
- For example, a root `1` with only a right child `-2` becomes `1,#,-2,#,#,`. An empty tree becomes `#,`.

TC: $O(n)$ for each operation. The values have bounded length, and each token is written or read once.

SC: $O(h)$ for the recursion stack, where $h$ is the tree height. Serialization produces a string of size $O(n)$, and deserialization uses $O(n)$ space for its by-value string parameter and $O(n)$ for the rebuilt tree.

**Code**:
```cpp
/**
 * Definition for a binary tree node.
 * struct TreeNode {
 *     int val;
 *     TreeNode *left;
 *     TreeNode *right;
 *     TreeNode(int x) : val(x), left(NULL), right(NULL) {}
 * };
 */
class Codec {
public:

    // Append the subtree in root-left-right order, including missing children.
    void preOrder(TreeNode* root, string &res){
        if(root){
            res += to_string(root->val) + ",";
            preOrder(root->left, res);
            preOrder(root->right, res);
        }
        else{
            res += "#,";
        }
    }

    // Read one subtree and leave idx at the token after it.
    TreeNode* readNode(string &str, int &idx){
        int end = str.find(',', idx);
        string token = str.substr(idx, end - idx);
        idx = end + 1;

        // A null token completes this subtree without reading child tokens.
        if(token == "#")    return NULL;
        TreeNode* node = new TreeNode(stoi(token));
        // The left call advances the shared cursor to the start of the right subtree.
        node->left = readNode(str, idx);
        node->right = readNode(str, idx);
        return node;
    }

    // Encodes a tree to a single string.
    string serialize(TreeNode* root) {
        string res = "";
        preOrder(root, res);

        return res;
    }

    // Decodes your encoded data to tree.
    TreeNode* deserialize(string data) {
        int pos = 0;
        return readNode(data, pos);
    }
};

// Your Codec object will be instantiated and called as such:
// Codec ser, deser;
// TreeNode* ans = deser.deserialize(ser.serialize(root));
```
