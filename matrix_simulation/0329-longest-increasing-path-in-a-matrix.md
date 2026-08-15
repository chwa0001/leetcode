---
title: "329. Longest Increasing Path in a Matrix"
leetcode_id: 329
difficulty: Hard
pattern: "Matrix Simulation"
tags:
  - leetcode/hard
  - pattern/matrix-simulation
  - google-interview
---

# 329. Longest Increasing Path in a Matrix

**Difficulty:** Hard  
**Pattern:** [[Matrix Simulation]]  
**LeetCode:** https://leetcode.com/problems/longest-increasing-path-in-a-matrix/

## Core Idea

Use the **Matrix Simulation** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Use DFS with memoization from each cell.
2. The DFS value is the longest increasing path starting at that cell.
3. Move only to neighbors with larger values.
4. Memoization prevents recomputing cells.
5. Answer is the max DFS value over all cells.

## Complexity

Time: O(mn). Space: O(mn).

## Final Python Code

```python
from typing import List
from functools import lru_cache

class Solution:
    def longestIncreasingPath(self, matrix: List[List[int]]) -> int:
        rows, cols = len(matrix), len(matrix[0])
        dirs = [(1,0), (-1,0), (0,1), (0,-1)]

        @lru_cache(None)
        def dfs(r, c):
            best = 1
            for dr, dc in dirs:
                nr, nc = r + dr, c + dc
                if 0 <= nr < rows and 0 <= nc < cols and matrix[nr][nc] > matrix[r][c]:
                    best = max(best, 1 + dfs(nr, nc))
            return best

        return max(dfs(r, c) for r in range(rows) for c in range(cols))
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
