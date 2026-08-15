---
title: "778. Swim in Rising Water"
leetcode_id: 778
difficulty: Hard
pattern: "Dijkstra Weighted Graph"
tags:
  - leetcode/hard
  - pattern/dijkstra-weighted-graph
  - google-interview
---

# 778. Swim in Rising Water

**Difficulty:** Hard  
**Pattern:** [[Dijkstra Weighted Graph]]  
**LeetCode:** https://leetcode.com/problems/swim-in-rising-water/

## Core Idea

Use the **Dijkstra Weighted Graph** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Treat grid value as time required to enter a cell.
2. We need a path minimizing the maximum value seen.
3. Use Dijkstra where path cost is `max(current_cost, grid[nr][nc])`.
4. Start from `(0,0)` with cost `grid[0][0]`.
5. The first time bottom-right is popped, it is optimal.

## Complexity

Time: O(n^2 log n). Space: O(n^2).

## Final Python Code

```python
from typing import List
import heapq

class Solution:
    def swimInWater(self, grid: List[List[int]]) -> int:
        n = len(grid)
        heap = [(grid[0][0], 0, 0)]
        seen = {(0, 0)}
        dirs = [(1,0), (-1,0), (0,1), (0,-1)]

        while heap:
            time, r, c = heapq.heappop(heap)
            if r == n - 1 and c == n - 1:
                return time

            for dr, dc in dirs:
                nr, nc = r + dr, c + dc
                if 0 <= nr < n and 0 <= nc < n and (nr, nc) not in seen:
                    seen.add((nr, nc))
                    heapq.heappush(heap, (max(time, grid[nr][nc]), nr, nc))

        return -1
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
