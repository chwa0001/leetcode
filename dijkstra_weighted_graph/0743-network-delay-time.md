---
title: "743. Network Delay Time"
leetcode_id: 743
difficulty: Medium
pattern: "Dijkstra Weighted Graph"
tags:
  - leetcode/medium
  - pattern/dijkstra-weighted-graph
  - google-interview
---

# 743. Network Delay Time

**Difficulty:** Medium  
**Pattern:** [[Dijkstra Weighted Graph]]  
**LeetCode:** https://leetcode.com/problems/network-delay-time/

## Core Idea

Use the **Dijkstra Weighted Graph** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Build adjacency list `u -> (v, weight)`.
2. Run Dijkstra from source `k` using a min-heap.
3. When a node is popped for the first time, its shortest distance is finalized.
4. Relax outgoing edges.
5. If all nodes are reached, return max shortest distance; otherwise -1.

## Complexity

Time: O(E log E). Space: O(V + E).

## Final Python Code

```python
from typing import List
from collections import defaultdict
import heapq

class Solution:
    def networkDelayTime(self, times: List[List[int]], n: int, k: int) -> int:
        graph = defaultdict(list)
        for u, v, w in times:
            graph[u].append((v, w))

        dist = {}
        heap = [(0, k)]

        while heap:
            d, node = heapq.heappop(heap)
            if node in dist:
                continue
            dist[node] = d
            for nei, w in graph[node]:
                if nei not in dist:
                    heapq.heappush(heap, (d + w, nei))

        return max(dist.values()) if len(dist) == n else -1
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
