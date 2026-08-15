---
title: "307. Range Sum Query Mutable"
leetcode_id: 307
difficulty: Medium
pattern: "Segment Tree Fenwick Tree"
tags:
  - leetcode/medium
  - pattern/segment-tree-fenwick-tree
  - google-interview
---

# 307. Range Sum Query Mutable

**Difficulty:** Medium  
**Pattern:** [[Segment Tree Fenwick Tree]]  
**LeetCode:** https://leetcode.com/problems/range-sum-query-mutable/

## Core Idea

Use the **Segment Tree Fenwick Tree** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Use Fenwick Tree for point updates and prefix sums.
2. Fenwick stores partial sums using lowbit.
3. To update index, add the delta through tree indices.
4. Range sum is `prefix(right) - prefix(left-1)`.

## Complexity

update/sumRange: O(log n). Space: O(n).

## Final Python Code

```python
from typing import List

class NumArray:
    def __init__(self, nums: List[int]):
        self.nums = nums[:]
        self.n = len(nums)
        self.bit = [0] * (self.n + 1)
        for i, x in enumerate(nums):
            self._add(i + 1, x)

    def _add(self, i, delta):
        while i <= self.n:
            self.bit[i] += delta
            i += i & -i

    def _sum(self, i):
        total = 0
        while i > 0:
            total += self.bit[i]
            i -= i & -i
        return total

    def update(self, index: int, val: int) -> None:
        delta = val - self.nums[index]
        self.nums[index] = val
        self._add(index + 1, delta)

    def sumRange(self, left: int, right: int) -> int:
        return self._sum(right + 1) - self._sum(left)
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
