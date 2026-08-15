---
title: "218. The Skyline Problem"
leetcode_id: 218
difficulty: Hard
pattern: "Divide and Conquer"
tags:
  - leetcode/hard
  - pattern/divide-and-conquer
  - google-interview
---

# 218. The Skyline Problem

**Difficulty:** Hard  
**Pattern:** [[Divide and Conquer]]  
**LeetCode:** https://leetcode.com/problems/the-skyline-problem/

## Core Idea

Use the **Divide and Conquer** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Convert each building into two events: start and end.
2. Sort events by x coordinate, with starts before ends at same x.
3. Use max-heap of active building heights with end positions.
4. Remove expired buildings while their end <= current x.
5. When current max height changes, append a key point.

## Complexity

Time: O(n log n). Space: O(n).

## Final Python Code

```python
from typing import List
import heapq

class Solution:
    def getSkyline(self, buildings: List[List[int]]) -> List[List[int]]:
        events = []
        for l, r, h in buildings:
            events.append((l, -h, r))
            events.append((r, 0, 0))
        events.sort()

        res = []
        heap = [(0, float("inf"))]  # negative height, end

        for x, neg_h, r in events:
            while heap and heap[0][1] <= x:
                heapq.heappop(heap)

            if neg_h:
                heapq.heappush(heap, (neg_h, r))

            height = -heap[0][0]
            if not res or res[-1][1] != height:
                res.append([x, height])

        return res
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
