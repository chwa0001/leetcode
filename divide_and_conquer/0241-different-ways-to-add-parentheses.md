---
title: "241. Different Ways to Add Parentheses"
leetcode_id: 241
difficulty: Medium
pattern: "Divide and Conquer"
tags:
  - leetcode/medium
  - pattern/divide-and-conquer
  - google-interview
---

# 241. Different Ways to Add Parentheses

**Difficulty:** Medium  
**Pattern:** [[Divide and Conquer]]  
**LeetCode:** https://leetcode.com/problems/different-ways-to-add-parentheses/

## Core Idea

Use the **Divide and Conquer** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Divide expression at every operator.
2. Recursively compute all possible results for left expression and right expression.
3. Combine every left result with every right result using the operator.
4. Memoize expression substrings to avoid repeated work.
5. If no operator exists, return the number itself.

## Complexity

Time: Catalan-style exponential output size. Space: O(number of substrings + output).

## Final Python Code

```python
from typing import List
from functools import lru_cache

class Solution:
    def diffWaysToCompute(self, expression: str) -> List[int]:
        @lru_cache(None)
        def dfs(expr):
            res = []
            for i, ch in enumerate(expr):
                if ch in "+-*":
                    left = dfs(expr[:i])
                    right = dfs(expr[i+1:])
                    for a in left:
                        for b in right:
                            if ch == "+":
                                res.append(a + b)
                            elif ch == "-":
                                res.append(a - b)
                            else:
                                res.append(a * b)
            if not res:
                res.append(int(expr))
            return tuple(res)

        return list(dfs(expression))
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
