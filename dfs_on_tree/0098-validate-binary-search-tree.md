---
title: "98. Validate Binary Search Tree"
leetcode_id: 98
difficulty: Medium
pattern: "DFS on Tree"
tags:
  - leetcode/medium
  - pattern/dfs-on-tree
  - google-interview
---

# 98. Validate Binary Search Tree

**Difficulty:** Medium  
**Pattern:** [[DFS on Tree]]  
**LeetCode:** https://leetcode.com/problems/validate-binary-search-tree/

## Core Idea

Use the **DFS on Tree** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. A valid BST requires every node to be inside a value range.
2. Pass lower and upper bounds during DFS.
3. For left child, upper bound becomes current value.
4. For right child, lower bound becomes current value.
5. Use strict inequality because duplicates are invalid in this problem.

## Complexity

Time: O(n). Space: O(h).

## Final Python Code

```python
from typing import Optional

class Solution:
    def isValidBST(self, root: Optional['TreeNode']) -> bool:
        def dfs(node, low, high):
            if not node:
                return True
            if not (low < node.val < high):
                return False
            return dfs(node.left, low, node.val) and dfs(node.right, node.val, high)

        return dfs(root, float("-inf"), float("inf"))
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
