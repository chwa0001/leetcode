---
title: "105. Construct Binary Tree from Preorder and Inorder Traversal"
leetcode_id: 105
difficulty: Medium
pattern: "DFS on Tree"
tags:
  - leetcode/medium
  - pattern/dfs-on-tree
  - google-interview
---

# 105. Construct Binary Tree from Preorder and Inorder Traversal

**Difficulty:** Medium  
**Pattern:** [[DFS on Tree]]  
**LeetCode:** https://leetcode.com/problems/construct-binary-tree-from-preorder-and-inorder-traversal/

## Core Idea

Use the **DFS on Tree** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Preorder gives root first.
2. Inorder tells how many nodes belong to left and right subtrees.
3. Build a map from inorder value to index for O(1) split lookup.
4. Use preorder index as a moving pointer.
5. Recursively build subtree bounded by inorder indices.

## Complexity

Time: O(n). Space: O(n).

## Final Python Code

```python
from typing import List, Optional

class Solution:
    def buildTree(self, preorder: List[int], inorder: List[int]) -> Optional['TreeNode']:
        pos = {v: i for i, v in enumerate(inorder)}
        pre_idx = 0

        def build(left, right):
            nonlocal pre_idx
            if left > right:
                return None

            root_val = preorder[pre_idx]
            pre_idx += 1
            root = TreeNode(root_val)

            mid = pos[root_val]
            root.left = build(left, mid - 1)
            root.right = build(mid + 1, right)
            return root

        return build(0, len(inorder) - 1)
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
