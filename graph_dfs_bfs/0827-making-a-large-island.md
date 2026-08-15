---
title: "827. Making A Large Island"
leetcode_id: 827
difficulty: Hard
pattern: "Graph DFS BFS"
tags:
  - leetcode/hard
  - pattern/graph-dfs-bfs
  - google-interview
---

# 827. Making A Large Island

**Difficulty:** Hard  
**Pattern:** [[Graph DFS BFS]]  
**LeetCode:** https://leetcode.com/problems/making-a-large-island/

## Core Idea

Use the **Graph DFS BFS** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. First label every existing island with a unique id greater than 1.
2. Store each island id's area in a dictionary.
3. For every water cell, check neighboring island ids.
4. Flipping this cell connects unique neighboring islands, so sum their areas plus 1.
5. Return the maximum possible area.
6. If grid has no zero, return total grid area.

## Complexity

Time: O(n^2). Space: O(n^2).

## Final Python Code

```python
from typing import List

class Solution:
    def largestIsland(self, grid: List[List[int]]) -> int:
        n = len(grid)
        area = {0: 0}
        island_id = 2

        def dfs(r, c, id_):
            if r < 0 or r == n or c < 0 or c == n or grid[r][c] != 1:
                return 0
            grid[r][c] = id_
            return 1 + dfs(r+1,c,id_) + dfs(r-1,c,id_) + dfs(r,c+1,id_) + dfs(r,c-1,id_)

        for r in range(n):
            for c in range(n):
                if grid[r][c] == 1:
                    area[island_id] = dfs(r, c, island_id)
                    island_id += 1

        ans = max(area.values(), default=0)
        dirs = [(1,0), (-1,0), (0,1), (0,-1)]

        for r in range(n):
            for c in range(n):
                if grid[r][c] == 0:
                    seen = set()
                    for dr, dc in dirs:
                        nr, nc = r + dr, c + dc
                        if 0 <= nr < n and 0 <= nc < n:
                            seen.add(grid[nr][nc])
                    ans = max(ans, 1 + sum(area[id_] for id_ in seen))

        return ans
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
