---
title: "200. Number of Islands"
leetcode_id: 200
difficulty: Medium
pattern: "Graph DFS BFS"
tags:
  - leetcode/medium
  - pattern/graph-dfs-bfs
  - google-interview
---

# 200. Number of Islands

**Difficulty:** Medium  
**Pattern:** [[Graph DFS BFS]]  
**LeetCode:** https://leetcode.com/problems/number-of-islands/

## Core Idea

Use the **Graph DFS BFS** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Scan every cell.
2. When you find land `'1'`, count a new island.
3. Use DFS/BFS to mark all connected land as visited.
4. Only connect in four directions.

## Complexity

Time: O(mn). Space: O(mn) worst-case recursion.

## Final Python Code

```python
from typing import List

class Solution:
    def numIslands(self, grid: List[List[str]]) -> int:
        rows, cols = len(grid), len(grid[0])
        ans = 0

        def dfs(r, c):
            if r < 0 or r == rows or c < 0 or c == cols or grid[r][c] != "1":
                return
            grid[r][c] = "0"
            dfs(r + 1, c)
            dfs(r - 1, c)
            dfs(r, c + 1)
            dfs(r, c - 1)

        for r in range(rows):
            for c in range(cols):
                if grid[r][c] == "1":
                    ans += 1
                    dfs(r, c)

        return ans
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
