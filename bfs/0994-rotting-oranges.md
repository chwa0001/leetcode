---
title: "994. Rotting Oranges"
leetcode_id: 994
difficulty: Medium
pattern: "BFS"
tags:
  - leetcode/medium
  - pattern/bfs
  - google-interview
---

# 994. Rotting Oranges

**Difficulty:** Medium  
**Pattern:** [[BFS]]  
**LeetCode:** https://leetcode.com/problems/rotting-oranges/

## Core Idea

Use the **BFS** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. This is multi-source BFS.
2. Put all initially rotten oranges into the queue.
3. Count fresh oranges.
4. Process BFS minute by minute.
5. When a rotten orange infects a fresh neighbor, decrement fresh count.
6. If fresh count reaches 0, return elapsed minutes; otherwise return -1 after BFS.

## Complexity

Time: O(mn). Space: O(mn).

## Final Python Code

```python
from typing import List
from collections import deque

class Solution:
    def orangesRotting(self, grid: List[List[int]]) -> int:
        rows, cols = len(grid), len(grid[0])
        q = deque()
        fresh = 0

        for r in range(rows):
            for c in range(cols):
                if grid[r][c] == 2:
                    q.append((r, c))
                elif grid[r][c] == 1:
                    fresh += 1

        minutes = 0
        dirs = [(1,0), (-1,0), (0,1), (0,-1)]

        while q and fresh:
            for _ in range(len(q)):
                r, c = q.popleft()
                for dr, dc in dirs:
                    nr, nc = r + dr, c + dc
                    if 0 <= nr < rows and 0 <= nc < cols and grid[nr][nc] == 1:
                        grid[nr][nc] = 2
                        fresh -= 1
                        q.append((nr, nc))
            minutes += 1

        return minutes if fresh == 0 else -1
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
