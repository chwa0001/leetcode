---
title: "695. Max Area of Island"
leetcode_id: 695
difficulty: Medium
pattern: "Graph DFS BFS"
tags:
  - leetcode/medium
  - pattern/graph-dfs-bfs
  - google-interview
---

# 695. Max Area of Island

**Difficulty:** Medium  
**Pattern:** [[Graph DFS BFS]]  
**LeetCode:** https://leetcode.com/problems/max-area-of-island/

## Core Idea

Use the **Graph DFS BFS** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Scan each cell.
2. When you find land, DFS to count the connected component area.
3. Mark visited cells by changing them to 0.
4. Track the maximum area.

## Complexity

Time: O(mn). Space: O(mn) worst-case recursion.

## Final Python Code

```python
from typing import List

class Solution:
    def maxAreaOfIsland(self, grid: List[List[int]]) -> int:
        rows, cols = len(grid), len(grid[0])

        def dfs(r, c):
            if r < 0 or r == rows or c < 0 or c == cols or grid[r][c] == 0:
                return 0
            grid[r][c] = 0
            return 1 + dfs(r+1,c) + dfs(r-1,c) + dfs(r,c+1) + dfs(r,c-1)

        ans = 0
        for r in range(rows):
            for c in range(cols):
                if grid[r][c] == 1:
                    ans = max(ans, dfs(r, c))
        return ans
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
