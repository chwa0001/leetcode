---
title: "46. Permutations"
leetcode_id: 46
difficulty: Medium
pattern: "Backtracking"
tags:
  - leetcode/medium
  - pattern/backtracking
  - google-interview
---

# 46. Permutations

**Difficulty:** Medium  
**Pattern:** [[Backtracking]]  
**LeetCode:** https://leetcode.com/problems/permutations/

## Core Idea

Use the **Backtracking** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Use a path and a `used` array.
2. At each depth, try every unused number.
3. Mark it used, recurse, then unmark.
4. When path length equals `n`, record one permutation.

## Complexity

Time: O(n! * n). Space: O(n) excluding output.

## Final Python Code

```python
from typing import List

class Solution:
    def permute(self, nums: List[int]) -> List[List[int]]:
        res = []
        path = []
        used = [False] * len(nums)

        def backtrack():
            if len(path) == len(nums):
                res.append(path.copy())
                return
            for i, x in enumerate(nums):
                if used[i]:
                    continue
                used[i] = True
                path.append(x)
                backtrack()
                path.pop()
                used[i] = False

        backtrack()
        return res
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
