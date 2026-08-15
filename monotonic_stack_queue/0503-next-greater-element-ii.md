---
title: "503. Next Greater Element II"
leetcode_id: 503
difficulty: Medium
pattern: "Monotonic Stack Queue"
tags:
  - leetcode/medium
  - pattern/monotonic-stack-queue
  - google-interview
---

# 503. Next Greater Element II

**Difficulty:** Medium  
**Pattern:** [[Monotonic Stack Queue]]  
**LeetCode:** https://leetcode.com/problems/next-greater-element-ii/

## Core Idea

Use the **Monotonic Stack Queue** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Circular array can be simulated by iterating `2n` times.
2. Use a decreasing stack of indices.
3. For each virtual index `i % n`, resolve all smaller stack-top elements.
4. Only push indices during the first pass to avoid duplicates.

## Complexity

Time: O(n). Space: O(n).

## Final Python Code

```python
from typing import List

class Solution:
    def nextGreaterElements(self, nums: List[int]) -> List[int]:
        n = len(nums)
        res = [-1] * n
        stack = []

        for i in range(2 * n):
            cur = nums[i % n]
            while stack and nums[stack[-1]] < cur:
                res[stack.pop()] = cur
            if i < n:
                stack.append(i)

        return res
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
