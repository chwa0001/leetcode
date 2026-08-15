---
title: "124. Binary Tree Maximum Path Sum"
leetcode_id: 124
difficulty: Hard
pattern: "DFS on Tree"
tags:
  - leetcode/hard
  - pattern/dfs-on-tree
  - google-interview
---

# 124. Binary Tree Maximum Path Sum

**Difficulty:** Hard  
**Pattern:** [[DFS on Tree]]  
**LeetCode:** https://leetcode.com/problems/binary-tree-maximum-path-sum/

## Core Idea

Use the **DFS on Tree** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. At each node, compute the best downward path starting from that node.
2. A path can pass through a node using left gain + node + right gain.
3. Negative child gains should be ignored by taking max with 0.
4. Update a global answer with the best path passing through each node.
5. Return node value plus the larger downward child gain.

## Complexity

Time: O(n). Space: O(h).

## Final Python Code

```python
from typing import Optional

class Solution:
    def maxPathSum(self, root: Optional['TreeNode']) -> int:
        ans = float("-inf")

        def gain(node):
            nonlocal ans
            if not node:
                return 0

            left = max(gain(node.left), 0)
            right = max(gain(node.right), 0)

            ans = max(ans, node.val + left + right)
            return node.val + max(left, right)

        gain(root)
        return ans
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
