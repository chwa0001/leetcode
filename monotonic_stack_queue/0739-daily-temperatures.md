---
title: "739. Daily Temperatures"
leetcode_id: 739
difficulty: Medium
pattern: "Monotonic Stack Queue"
tags:
  - leetcode/medium
  - pattern/monotonic-stack-queue
  - google-interview
---

# 739. Daily Temperatures

**Difficulty:** Medium  
**Pattern:** [[Monotonic Stack Queue]]  
**LeetCode:** https://leetcode.com/problems/daily-temperatures/

## Core Idea

Use the **Monotonic Stack Queue** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Use a decreasing stack of indices whose warmer day has not been found.
2. For each day, while current temperature is warmer than stack top, pop it.
3. The difference in indices is the waiting days.
4. Push current index.

## Complexity

Time: O(n). Space: O(n).

## Final Python Code

```python
from typing import List

class Solution:
    def dailyTemperatures(self, temperatures: List[int]) -> List[int]:
        res = [0] * len(temperatures)
        stack = []

        for i, temp in enumerate(temperatures):
            while stack and temp > temperatures[stack[-1]]:
                j = stack.pop()
                res[j] = i - j
            stack.append(i)

        return res
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
