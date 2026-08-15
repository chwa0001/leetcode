---
title: "42. Trapping Rain Water"
leetcode_id: 42
difficulty: Hard
pattern: "Two Pointers"
tags:
  - leetcode/hard
  - pattern/two-pointers
  - google-interview
---

# 42. Trapping Rain Water

**Difficulty:** Hard  
**Pattern:** [[Two Pointers]]  
**LeetCode:** https://leetcode.com/problems/trapping-rain-water/

## Core Idea

Use the **Two Pointers** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Use two pointers from both ends.
2. Maintain `left_max` and `right_max`.
3. The side with smaller current height determines safely trapped water.
4. Move that side inward and add `max_so_far - height` if positive.

## Complexity

Time: O(n). Space: O(1).

## Final Python Code

```python
from typing import List

class Solution:
    def trap(self, height: List[int]) -> int:
        left, right = 0, len(height) - 1
        left_max = right_max = 0
        water = 0

        while left < right:
            if height[left] < height[right]:
                left_max = max(left_max, height[left])
                water += left_max - height[left]
                left += 1
            else:
                right_max = max(right_max, height[right])
                water += right_max - height[right]
                right -= 1
        return water
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
