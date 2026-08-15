---
title: "39. Combination Sum"
leetcode_id: 39
difficulty: Medium
pattern: "Backtracking"
tags:
  - leetcode/medium
  - pattern/backtracking
  - google-interview
---

# 39. Combination Sum

**Difficulty:** Medium  
**Pattern:** [[Backtracking]]  
**LeetCode:** https://leetcode.com/problems/combination-sum/

## Core Idea

Use the **Backtracking** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Sort candidates optionally for pruning.
2. Use DFS with index `start` so combinations are non-decreasing and duplicates by order are avoided.
3. For each candidate from `start`, choose it and reduce remaining target.
4. Because each number can be reused, recursive call keeps the same index.
5. Stop when remaining target is 0.

## Complexity

Time: exponential in output size. Space: O(target / min(candidates)) recursion excluding output.

## Final Python Code

```python
from typing import List

class Solution:
    def combinationSum(self, candidates: List[int], target: int) -> List[List[int]]:
        candidates.sort()
        res = []
        path = []

        def dfs(start, remain):
            if remain == 0:
                res.append(path.copy())
                return
            for i in range(start, len(candidates)):
                x = candidates[i]
                if x > remain:
                    break
                path.append(x)
                dfs(i, remain - x)
                path.pop()

        dfs(0, target)
        return res
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
