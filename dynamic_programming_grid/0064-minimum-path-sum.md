---
title: "64. Minimum Path Sum"
leetcode_id: 64
difficulty: Medium
pattern: "Dynamic Programming Grid"
tags:
  - leetcode/medium
  - pattern/dynamic-programming-grid
  - google-interview
---

# 64. Minimum Path Sum

**Difficulty:** Medium  
**Pattern:** [[Dynamic Programming Grid]]  
**LeetCode:** https://leetcode.com/problems/minimum-path-sum/

## Core Idea

Use the **Dynamic Programming Grid** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Each cell's best cost is its value plus min(top, left).
2. Use one-dimensional DP.
3. Initialize first row cumulatively.
4. For each later row, update first column cumulatively, then update remaining columns.

## Complexity

Time: O(mn). Space: O(n).

## Final Python Code

```python
from typing import List

class Solution:
    def minPathSum(self, grid: List[List[int]]) -> int:
        rows, cols = len(grid), len(grid[0])
        dp = [0] * cols
        dp[0] = grid[0][0]

        for c in range(1, cols):
            dp[c] = dp[c - 1] + grid[0][c]

        for r in range(1, rows):
            dp[0] += grid[r][0]
            for c in range(1, cols):
                dp[c] = min(dp[c], dp[c - 1]) + grid[r][c]

        return dp[-1]
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
