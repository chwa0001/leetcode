---
title: "55. Jump Game"
leetcode_id: 55
difficulty: Medium
pattern: "Greedy"
tags:
  - leetcode/medium
  - pattern/greedy
  - google-interview
---

# 55. Jump Game

**Difficulty:** Medium  
**Pattern:** [[Greedy]]  
**LeetCode:** https://leetcode.com/problems/jump-game/

## Core Idea

Use the **Greedy** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Track the farthest reachable index.
2. Scan left to right.
3. If current index is beyond farthest reach, return false.
4. Update farthest with `i + nums[i]`.
5. If scan completes, the last index is reachable.

## Complexity

Time: O(n). Space: O(1).

## Final Python Code

```python
from typing import List

class Solution:
    def canJump(self, nums: List[int]) -> bool:
        farthest = 0

        for i, jump in enumerate(nums):
            if i > farthest:
                return False
            farthest = max(farthest, i + jump)

        return True
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
