---
title: "236. Lowest Common Ancestor of a Binary Tree"
leetcode_id: 236
difficulty: Medium
pattern: "DFS on Tree"
tags:
  - leetcode/medium
  - pattern/dfs-on-tree
  - google-interview
---

# 236. Lowest Common Ancestor of a Binary Tree

**Difficulty:** Medium  
**Pattern:** [[DFS on Tree]]  
**LeetCode:** https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree/

## Core Idea

Use the **DFS on Tree** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Use postorder DFS.
2. If current node is null, return null.
3. If current node is `p` or `q`, return current node.
4. Search left and right subtrees.
5. If both sides return non-null, current node is the LCA.
6. Otherwise return the non-null side.

## Complexity

Time: O(n). Space: O(h).

## Final Python Code

```python
from typing import Optional

class Solution:
    def lowestCommonAncestor(self, root: 'TreeNode', p: 'TreeNode', q: 'TreeNode') -> 'TreeNode':
        if not root or root == p or root == q:
            return root

        left = self.lowestCommonAncestor(root.left, p, q)
        right = self.lowestCommonAncestor(root.right, p, q)

        if left and right:
            return root
        return left or right
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
