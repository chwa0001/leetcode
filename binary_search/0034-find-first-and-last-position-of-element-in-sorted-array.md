---
title: "34. Find First and Last Position of Element in Sorted Array"
leetcode_id: 34
difficulty: Medium
pattern: "Binary Search"
tags:
  - leetcode/medium
  - pattern/binary-search
  - google-interview
---

# 34. Find First and Last Position of Element in Sorted Array

**Difficulty:** Medium  
**Pattern:** [[Binary Search]]  
**LeetCode:** https://leetcode.com/problems/find-first-and-last-position-of-element-in-sorted-array/

## Core Idea

Use the **Binary Search** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Write a helper `lower_bound(x)` returning the first index whose value is `>= x`.
2. The first occurrence of target is `lower_bound(target)`.
3. The first index after the target range is `lower_bound(target + 1)`.
4. Validate that the first occurrence is in bounds and equals target.
5. Return `[first, last]`, where `last = lower_bound(target + 1) - 1`.

## Complexity

Time: O(log n). Space: O(1).

## Final Python Code

```python
from typing import List

class Solution:
    def searchRange(self, nums: List[int], target: int) -> List[int]:
        def lower_bound(x: int) -> int:
            left, right = 0, len(nums)
            while left < right:
                mid = (left + right) // 2
                if nums[mid] < x:
                    left = mid + 1
                else:
                    right = mid
            return left

        first = lower_bound(target)
        if first == len(nums) or nums[first] != target:
            return [-1, -1]
        last = lower_bound(target + 1) - 1
        return [first, last]
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
