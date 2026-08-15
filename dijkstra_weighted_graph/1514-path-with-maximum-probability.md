---
title: "1514. Path with Maximum Probability"
leetcode_id: 1514
difficulty: Medium
pattern: "Dijkstra Weighted Graph"
tags:
  - leetcode/medium
  - pattern/dijkstra-weighted-graph
  - google-interview
---

# 1514. Path with Maximum Probability

**Difficulty:** Medium  
**Pattern:** [[Dijkstra Weighted Graph]]  
**LeetCode:** https://leetcode.com/problems/path-with-maximum-probability/

## Core Idea

Use the **Dijkstra Weighted Graph** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. This is Dijkstra with multiplication probability and max-heap.
2. Build undirected graph with edge probabilities.
3. Use negative probability in Python heap to simulate max-heap.
4. When target is popped, return its probability.
5. Relax neighbor if new probability is larger than known probability.

## Complexity

Time: O(E log V). Space: O(V + E).

## Final Python Code

```python
from typing import List
from collections import defaultdict
import heapq

class Solution:
    def maxProbability(self, n: int, edges: List[List[int]], succProb: List[float], start_node: int, end_node: int) -> float:
        graph = defaultdict(list)
        for (u, v), p in zip(edges, succProb):
            graph[u].append((v, p))
            graph[v].append((u, p))

        best = [0.0] * n
        best[start_node] = 1.0
        heap = [(-1.0, start_node)]

        while heap:
            neg_p, node = heapq.heappop(heap)
            p = -neg_p
            if node == end_node:
                return p
            if p < best[node]:
                continue
            for nei, edge_p in graph[node]:
                np = p * edge_p
                if np > best[nei]:
                    best[nei] = np
                    heapq.heappush(heap, (-np, nei))

        return 0.0
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
