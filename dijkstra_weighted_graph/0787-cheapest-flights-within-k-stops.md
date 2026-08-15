---
title: "787. Cheapest Flights Within K Stops"
leetcode_id: 787
difficulty: Medium
pattern: "Dijkstra Weighted Graph"
tags:
  - leetcode/medium
  - pattern/dijkstra-weighted-graph
  - google-interview
---

# 787. Cheapest Flights Within K Stops

**Difficulty:** Medium  
**Pattern:** [[Dijkstra Weighted Graph]]  
**LeetCode:** https://leetcode.com/problems/cheapest-flights-within-k-stops/

## Core Idea

Use the **Dijkstra Weighted Graph** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Use a modified shortest path with stop count.
2. State is `(cost, city, stops_used)`.
3. Use a min-heap ordered by cost.
4. When destination is popped, return cost.
5. Only expand if stops used is at most `k`.
6. Track best known stops/cost carefully; a simple visited city is invalid because fewer stops may matter.

## Complexity

Time: O(E log E) typical. Space: O(V + E).

## Final Python Code

```python
from typing import List
from collections import defaultdict
import heapq

class Solution:
    def findCheapestPrice(self, n: int, flights: List[List[int]], src: int, dst: int, k: int) -> int:
        graph = defaultdict(list)
        for u, v, price in flights:
            graph[u].append((v, price))

        heap = [(0, src, 0)]
        best_stops = {}

        while heap:
            cost, city, stops = heapq.heappop(heap)
            if city == dst:
                return cost
            if stops > k:
                continue
            if city in best_stops and best_stops[city] < stops:
                continue
            best_stops[city] = stops

            for nei, price in graph[city]:
                heapq.heappush(heap, (cost + price, nei, stops + 1))

        return -1
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
