---
title: "295. Find Median from Data Stream"
leetcode_id: 295
difficulty: Hard
pattern: "Heap Priority Queue"
tags:
  - leetcode/hard
  - pattern/heap-priority-queue
  - google-interview
---

# 295. Find Median from Data Stream

**Difficulty:** Hard  
**Pattern:** [[Heap Priority Queue]]  
**LeetCode:** https://leetcode.com/problems/find-median-from-data-stream/

## Core Idea

Use the **Heap Priority Queue** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Maintain two heaps.
2. Left heap is max-heap for smaller half using negative values.
3. Right heap is min-heap for larger half.
4. After insertion, rebalance so sizes differ by at most one.
5. Median is top of larger heap, or average of both tops if sizes equal.

## Complexity

addNum: O(log n). findMedian: O(1). Space: O(n).

## Final Python Code

```python
import heapq

class MedianFinder:
    def __init__(self):
        self.small = []  # max-heap by negative values
        self.large = []  # min-heap

    def addNum(self, num: int) -> None:
        heapq.heappush(self.small, -num)

        if self.large and -self.small[0] > self.large[0]:
            heapq.heappush(self.large, -heapq.heappop(self.small))

        if len(self.small) > len(self.large) + 1:
            heapq.heappush(self.large, -heapq.heappop(self.small))
        if len(self.large) > len(self.small) + 1:
            heapq.heappush(self.small, -heapq.heappop(self.large))

    def findMedian(self) -> float:
        if len(self.small) > len(self.large):
            return float(-self.small[0])
        if len(self.large) > len(self.small):
            return float(self.large[0])
        return (-self.small[0] + self.large[0]) / 2
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
