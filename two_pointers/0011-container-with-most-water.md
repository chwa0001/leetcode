---
title: "11. Container With Most Water"
leetcode_id: 11
difficulty: Medium
pattern: "Two Pointers"
tags:
  - leetcode/medium
  - pattern/two-pointers
  - google-interview
---

# 11. Container With Most Water

**Difficulty:** Medium  
**Pattern:** [[Two Pointers]]  
**LeetCode:** https://leetcode.com/problems/container-with-most-water/

## Core Idea

Use the **Two Pointers** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Place one pointer at each end.
2. Area is width times the shorter height.
3. Move the pointer with the smaller height because the current smaller wall limits the area.
4. Keep the maximum area seen.

## Complexity

Time: O(n). Space: O(1).

## Final Python Code

```python
from typing import List

class Solution:
    def maxArea(self, height: List[int]) -> int:
        left, right = 0, len(height) - 1
        ans = 0
        while left < right:
            ans = max(ans, (right - left) * min(height[left], height[right]))
            if height[left] < height[right]:
                left += 1
            else:
                right -= 1
        return ans
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
