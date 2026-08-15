---
title: "547. Number of Provinces"
leetcode_id: 547
difficulty: Medium
pattern: "Union Find DSU"
tags:
  - leetcode/medium
  - pattern/union-find-dsu
  - google-interview
---

# 547. Number of Provinces

**Difficulty:** Medium  
**Pattern:** [[Union Find DSU]]  
**LeetCode:** https://leetcode.com/problems/number-of-provinces/

## Core Idea

Use the **Union Find DSU** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Each city starts as its own province.
2. For every connection matrix entry `isConnected[i][j] == 1`, union `i` and `j`.
3. Count unique DSU roots at the end.

## Complexity

Time: O(n^2 α(n)). Space: O(n).

## Final Python Code

```python
from typing import List

class Solution:
    def findCircleNum(self, isConnected: List[List[int]]) -> int:
        n = len(isConnected)
        parent = list(range(n))

        def find(x):
            while parent[x] != x:
                parent[x] = parent[parent[x]]
                x = parent[x]
            return x

        def union(a, b):
            ra, rb = find(a), find(b)
            if ra != rb:
                parent[rb] = ra

        for i in range(n):
            for j in range(i + 1, n):
                if isConnected[i][j] == 1:
                    union(i, j)

        return len({find(i) for i in range(n)})
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
