---
title: "102. Binary Tree Level Order Traversal"
leetcode_id: 102
difficulty: Medium
pattern: "BFS"
tags:
  - leetcode/medium
  - pattern/bfs
  - google-interview
---

# 102. Binary Tree Level Order Traversal

**Difficulty:** Medium  
**Pattern:** [[BFS]]  
**LeetCode:** https://leetcode.com/problems/binary-tree-level-order-traversal/

## Core Idea

Use the **BFS** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Use a queue starting from root.
2. For each level, process exactly the current queue size.
3. Append child nodes for the next level.
4. Collect values level by level.

## Complexity

Time: O(n). Space: O(width).

## Final Python Code

```python
from typing import List, Optional
from collections import deque

class Solution:
    def levelOrder(self, root: Optional['TreeNode']) -> List[List[int]]:
        if not root:
            return []

        res = []
        q = deque([root])

        while q:
            level = []
            for _ in range(len(q)):
                node = q.popleft()
                level.append(node.val)
                if node.left:
                    q.append(node.left)
                if node.right:
                    q.append(node.right)
            res.append(level)

        return res
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
