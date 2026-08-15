---
title: "305. Number of Islands II"
leetcode_id: 305
difficulty: Hard
pattern: "Union Find DSU"
tags:
  - leetcode/hard
  - pattern/union-find-dsu
  - google-interview
---

# 305. Number of Islands II

**Difficulty:** Hard  
**Pattern:** [[Union Find DSU]]  
**LeetCode:** https://leetcode.com/problems/number-of-islands-ii/

## Core Idea

Use the **Union Find DSU** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Start with an all-water grid.
2. When adding land, create a new island count.
3. Union it with adjacent existing land cells.
4. If two different islands merge, decrement count.
5. Append island count after each operation.
6. Handle duplicate land additions by appending current count unchanged.

## Complexity

Time: O(p α(p)), where p is number of positions. Space: O(p).

## Final Python Code

```python
from typing import List

class Solution:
    def numIslands2(self, m: int, n: int, positions: List[List[int]]) -> List[int]:
        parent = {}
        rank = {}
        count = 0
        res = []

        def find(x):
            if parent[x] != x:
                parent[x] = find(parent[x])
            return parent[x]

        def union(a, b):
            nonlocal count
            ra, rb = find(a), find(b)
            if ra == rb:
                return
            if rank[ra] < rank[rb]:
                parent[ra] = rb
            elif rank[ra] > rank[rb]:
                parent[rb] = ra
            else:
                parent[rb] = ra
                rank[ra] += 1
            count -= 1

        dirs = [(1,0), (-1,0), (0,1), (0,-1)]

        for r, c in positions:
            cell = (r, c)
            if cell in parent:
                res.append(count)
                continue

            parent[cell] = cell
            rank[cell] = 0
            count += 1

            for dr, dc in dirs:
                nr, nc = r + dr, c + dc
                nei = (nr, nc)
                if 0 <= nr < m and 0 <= nc < n and nei in parent:
                    union(cell, nei)

            res.append(count)

        return res
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
