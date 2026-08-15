---
title: "215. Kth Largest Element in an Array"
leetcode_id: 215
difficulty: Medium
pattern: "Heap Priority Queue"
tags:
  - leetcode/medium
  - pattern/heap-priority-queue
  - google-interview
---

# 215. Kth Largest Element in an Array

**Difficulty:** Medium  
**Pattern:** [[Heap Priority Queue]]  
**LeetCode:** https://leetcode.com/problems/kth-largest-element-in-an-array/

## Core Idea

Use the **Heap Priority Queue** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Use a min-heap of size `k`.
2. Push numbers into heap.
3. Whenever heap size exceeds `k`, pop the smallest.
4. At the end, the heap root is the kth largest.

## Complexity

Time: O(n log k). Space: O(k).

## Final Python Code

```python
from typing import List
import heapq

class Solution:
    def findKthLargest(self, nums: List[int], k: int) -> int:
        heap = []
        for x in nums:
            heapq.heappush(heap, x)
            if len(heap) > k:
                heapq.heappop(heap)
        return heap[0]
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
