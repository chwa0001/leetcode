---
title: "17. Letter Combinations of a Phone Number"
leetcode_id: 17
difficulty: Medium
pattern: "Backtracking"
tags:
  - leetcode/medium
  - pattern/backtracking
  - google-interview
---

# 17. Letter Combinations of a Phone Number

**Difficulty:** Medium  
**Pattern:** [[Backtracking]]  
**LeetCode:** https://leetcode.com/problems/letter-combinations-of-a-phone-number/

## Core Idea

Use the **Backtracking** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Map each digit to its letters.
2. Backtrack over digit positions.
3. At each position, try every possible letter.
4. When path length equals digits length, add a complete combination.

## Complexity

Time: O(4^n * n). Space: O(n) recursion excluding output.

## Final Python Code

```python
from typing import List

class Solution:
    def letterCombinations(self, digits: str) -> List[str]:
        if not digits:
            return []

        mp = {
            "2": "abc", "3": "def", "4": "ghi", "5": "jkl",
            "6": "mno", "7": "pqrs", "8": "tuv", "9": "wxyz"
        }
        res = []
        path = []

        def backtrack(i):
            if i == len(digits):
                res.append("".join(path))
                return
            for ch in mp[digits[i]]:
                path.append(ch)
                backtrack(i + 1)
                path.pop()

        backtrack(0)
        return res
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
