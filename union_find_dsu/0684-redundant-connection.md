---
title: "684. Redundant Connection"
leetcode_id: 684
difficulty: Medium
pattern: "Union Find DSU"
tags:
  - leetcode/medium
  - pattern/union-find-dsu
  - google-interview
---

# 684. Redundant Connection

**Difficulty:** Medium  
**Pattern:** [[Union Find DSU]]  
**LeetCode:** https://leetcode.com/problems/redundant-connection/

## Core Idea

Use the **Union Find DSU** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. In an undirected graph that should be a tree, an edge is redundant if its endpoints are already connected.
2. Initialize DSU parent and rank.
3. For each edge, try union.
4. If union fails, that edge creates a cycle and is the answer.

## Complexity

Time: O(n α(n)). Space: O(n).

## Final Python Code

```python
from typing import List

class Solution:
    def findRedundantConnection(self, edges: List[List[int]]) -> List[int]:
        n = len(edges)
        parent = list(range(n + 1))
        rank = [0] * (n + 1)

        def find(x):
            while parent[x] != x:
                parent[x] = parent[parent[x]]
                x = parent[x]
            return x

        def union(a, b):
            ra, rb = find(a), find(b)
            if ra == rb:
                return False
            if rank[ra] < rank[rb]:
                parent[ra] = rb
            elif rank[ra] > rank[rb]:
                parent[rb] = ra
            else:
                parent[rb] = ra
                rank[ra] += 1
            return True

        for a, b in edges:
            if not union(a, b):
                return [a, b]
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
