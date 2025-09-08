# ✅ Maximum Depth of Binary Tree

## 📚 Problem Description

Given the **root of a binary tree**, the goal is to find its **maximum depth**.

* The **maximum depth** is the number of nodes along the longest path from the root node down to the farthest leaf node.

---

## 🔍 Approach

We use a **recursive solution** that works as follows:

1. **Base Case**:
   If the current node is `nullptr`, return `0` (an empty tree has depth 0).

2. **Recursive Case**:

   * Recursively compute the depth of the left and right subtrees.
   * The depth at the current node is the **maximum of left and right subtree depths + 1**.

---

## ⚡️ Time & Space Complexity

| Complexity | Analysis                                                                     |
| ---------- | ---------------------------------------------------------------------------- |
| Time       | O(N), where N is the number of nodes in the tree (each node is visited once) |
| Space      | O(H), where H is the height of the tree (due to recursive call stack)        |

---

## ✅ Solution Code

```cpp
class Solution {
public:
    int maxDepth(TreeNode* root) {
        if (root == nullptr) {
            return 0;
        }
        int left = maxDepth(root->left);
        int right = maxDepth(root->right);
        return max(left, right) + 1;
    }
};
```

---

## 🌳 Example

### Input:

```
        1
       / \
      2   3
         /
        4
```

### Output:

```
3
```

---

## 🎯 Key Takeaway

This problem is a classic example of **tree traversal using recursion**.
It helps strengthen the understanding of breaking down a problem into subproblems and using simple base cases.


