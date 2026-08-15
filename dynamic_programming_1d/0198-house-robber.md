---
title: "198. House Robber"
leetcode_id: 198
difficulty: Medium
pattern: "Dynamic Programming 1D"
tags:
  - leetcode/medium
  - pattern/dynamic-programming-1d
  - google-interview
---

# 198. House Robber

**Difficulty:** Medium  
**Pattern:** [[Dynamic Programming 1D]]  
**LeetCode:** https://leetcode.com/problems/house-robber/

## Core Idea

Use the **Dynamic Programming 1D** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. At each house, choose between robbing it or skipping it.
2. `rob = previous skip + current money`.
3. `skip = max(previous rob, previous skip)`.
4. Keep only two variables instead of a full DP array.

## Complexity

Time: O(n). Space: O(1).

## Final Python Code

```python
from typing import List

class Solution:
    def rob(self, nums: List[int]) -> int:
        rob, skip = 0, 0

        for x in nums:
            new_rob = skip + x
            new_skip = max(rob, skip)
            rob, skip = new_rob, new_skip

        return max(rob, skip)
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
