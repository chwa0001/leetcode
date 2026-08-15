---
title: "33. Search in Rotated Sorted Array"
leetcode_id: 33
difficulty: Medium
pattern: "Binary Search"
tags:
  - leetcode/medium
  - pattern/binary-search
  - google-interview
---

# 33. Search in Rotated Sorted Array

**Difficulty:** Medium  
**Pattern:** [[Binary Search]]  
**LeetCode:** https://leetcode.com/problems/search-in-rotated-sorted-array/

## Core Idea

Use the **Binary Search** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Use binary search, but decide which half is sorted at each step.
2. Compare `nums[left] <= nums[mid]` to know whether the left half is sorted.
3. If target lies inside the sorted half, shrink into that half; otherwise search the other half.
4. Return the index when found; return `-1` otherwise.

## Complexity

Time: O(log n). Space: O(1).

## Final Python Code

```python
from typing import List

class Solution:
    def search(self, nums: List[int], target: int) -> int:
        left, right = 0, len(nums) - 1
        while left <= right:
            mid = (left + right) // 2
            if nums[mid] == target:
                return mid

            if nums[left] <= nums[mid]:
                if nums[left] <= target < nums[mid]:
                    right = mid - 1
                else:
                    left = mid + 1
            else:
                if nums[mid] < target <= nums[right]:
                    left = mid + 1
                else:
                    right = mid - 1
        return -1
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
