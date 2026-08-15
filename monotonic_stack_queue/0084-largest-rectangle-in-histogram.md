---
title: "84. Largest Rectangle in Histogram"
leetcode_id: 84
difficulty: Hard
pattern: "Monotonic Stack Queue"
tags:
  - leetcode/hard
  - pattern/monotonic-stack-queue
  - google-interview
---

# 84. Largest Rectangle in Histogram

**Difficulty:** Hard  
**Pattern:** [[Monotonic Stack Queue]]  
**LeetCode:** https://leetcode.com/problems/largest-rectangle-in-histogram/

## Core Idea

Use the **Monotonic Stack Queue** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Use increasing stack of bar indices.
2. Append a sentinel height 0 to flush the stack at the end.
3. When current height is lower than stack top, that top bar's right boundary is current index.
4. After popping, left boundary is new stack top.
5. Compute area with popped height and width.

## Complexity

Time: O(n). Space: O(n).

## Final Python Code

```python
from typing import List

class Solution:
    def largestRectangleArea(self, heights: List[int]) -> int:
        stack = []
        ans = 0
        heights.append(0)

        for i, h in enumerate(heights):
            while stack and heights[stack[-1]] > h:
                height = heights[stack.pop()]
                left = stack[-1] if stack else -1
                width = i - left - 1
                ans = max(ans, height * width)
            stack.append(i)

        heights.pop()
        return ans
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
