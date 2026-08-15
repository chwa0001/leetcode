---
title: "215. Kth Largest Element in an Array"
leetcode_id: 215
difficulty: Medium
pattern: "Divide and Conquer"
tags:
  - leetcode/medium
  - pattern/divide-and-conquer
  - google-interview
---

# 215. Kth Largest Element in an Array

**Difficulty:** Medium  
**Pattern:** [[Divide and Conquer]]  
**LeetCode:** https://leetcode.com/problems/kth-largest-element-in-an-array/

## Core Idea

Use the **Divide and Conquer** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Use Quickselect for average linear time.
2. Convert kth largest to index `len(nums) - k` in sorted ascending order.
3. Partition around a pivot.
4. If pivot index is target, return it.
5. Otherwise search only the side containing the target index.

## Complexity

Average Time: O(n). Worst Time: O(n^2). Space: O(1).

## Final Python Code

```python
from typing import List
import random

class Solution:
    def findKthLargest(self, nums: List[int], k: int) -> int:
        target = len(nums) - k

        def partition(left, right):
            pivot_idx = random.randint(left, right)
            nums[pivot_idx], nums[right] = nums[right], nums[pivot_idx]
            pivot = nums[right]
            store = left

            for i in range(left, right):
                if nums[i] < pivot:
                    nums[store], nums[i] = nums[i], nums[store]
                    store += 1

            nums[store], nums[right] = nums[right], nums[store]
            return store

        left, right = 0, len(nums) - 1
        while True:
            p = partition(left, right)
            if p == target:
                return nums[p]
            if p < target:
                left = p + 1
            else:
                right = p - 1
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
