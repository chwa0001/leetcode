---
title: "45. Jump Game II"
leetcode_id: 45
difficulty: Medium
pattern: "Greedy"
tags:
  - leetcode/medium
  - pattern/greedy
  - google-interview
---

# 45. Jump Game II

**Difficulty:** Medium  
**Pattern:** [[Greedy]]  
**LeetCode:** https://leetcode.com/problems/jump-game-ii/

## Core Idea

Use the **Greedy** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Use greedy BFS-like range expansion.
2. Current range `[0..cur_end]` is reachable with current jumps.
3. Scan within this range and track farthest next reach.
4. When index reaches `cur_end`, one more jump is needed and range extends to farthest.
5. Stop before last index because no jump is needed from the end.

## Complexity

Time: O(n). Space: O(1).

## Final Python Code

```python
from typing import List

class Solution:
    def jump(self, nums: List[int]) -> int:
        jumps = 0
        cur_end = 0
        farthest = 0

        for i in range(len(nums) - 1):
            farthest = max(farthest, i + nums[i])
            if i == cur_end:
                jumps += 1
                cur_end = farthest

        return jumps
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
