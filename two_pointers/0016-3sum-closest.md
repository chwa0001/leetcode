---
title: "16. 3Sum Closest"
leetcode_id: 16
difficulty: Medium
pattern: "Two Pointers"
tags:
  - leetcode/medium
  - pattern/two-pointers
  - google-interview
---

# 16. 3Sum Closest

**Difficulty:** Medium  
**Pattern:** [[Two Pointers]]  
**LeetCode:** https://leetcode.com/problems/3sum-closest/

## Core Idea

Use the **Two Pointers** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Sort the array.
2. Fix one number and use two pointers for the remaining two.
3. Track the sum with minimum absolute difference from target.
4. If sum is smaller than target, move left pointer right.
5. If sum is larger than target, move right pointer left.
6. If exact match is found, return immediately.

## Complexity

Time: O(n^2). Space: O(1).

## Final Python Code

```python
from typing import List

class Solution:
    def threeSumClosest(self, nums: List[int], target: int) -> int:
        nums.sort()
        closest = nums[0] + nums[1] + nums[2]

        for i in range(len(nums) - 2):
            left, right = i + 1, len(nums) - 1
            while left < right:
                s = nums[i] + nums[left] + nums[right]
                if abs(s - target) < abs(closest - target):
                    closest = s
                if s < target:
                    left += 1
                elif s > target:
                    right -= 1
                else:
                    return target
        return closest
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
