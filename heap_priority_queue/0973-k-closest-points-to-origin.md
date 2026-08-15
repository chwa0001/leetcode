---
title: "973. K Closest Points to Origin"
leetcode_id: 973
difficulty: Medium
pattern: "Heap Priority Queue"
tags:
  - leetcode/medium
  - pattern/heap-priority-queue
  - google-interview
---

# 973. K Closest Points to Origin

**Difficulty:** Medium  
**Pattern:** [[Heap Priority Queue]]  
**LeetCode:** https://leetcode.com/problems/k-closest-points-to-origin/

## Core Idea

Use the **Heap Priority Queue** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Distance comparison does not need square root.
2. Use max-heap of size k by pushing negative squared distance.
3. If heap grows beyond k, pop the farthest point.
4. Return points left in the heap.

## Complexity

Time: O(n log k). Space: O(k).

## Final Python Code

```python
from typing import List
import heapq

class Solution:
    def kClosest(self, points: List[List[int]], k: int) -> List[List[int]]:
        heap = []

        for x, y in points:
            dist = x * x + y * y
            heapq.heappush(heap, (-dist, x, y))
            if len(heap) > k:
                heapq.heappop(heap)

        return [[x, y] for _, x, y in heap]
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
