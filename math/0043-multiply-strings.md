---
title: "43. Multiply Strings"
leetcode_id: 43
difficulty: Medium
pattern: "Math"
tags:
  - leetcode/medium
  - pattern/math
  - google-interview
---

# 43. Multiply Strings

**Difficulty:** Medium  
**Pattern:** [[Math]]  
**LeetCode:** https://leetcode.com/problems/multiply-strings/

## Core Idea

Use the **Math** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Simulate grade-school multiplication.
2. Use an array of length `len(num1)+len(num2)` for digit results.
3. Multiply every digit pair from right to left.
4. Add product to the correct positions with carry.
5. Strip leading zeros.

## Complexity

Time: O(mn). Space: O(m+n).

## Final Python Code

```python
class Solution:
    def multiply(self, num1: str, num2: str) -> str:
        if num1 == "0" or num2 == "0":
            return "0"

        m, n = len(num1), len(num2)
        res = [0] * (m + n)

        for i in range(m - 1, -1, -1):
            for j in range(n - 1, -1, -1):
                product = int(num1[i]) * int(num2[j])
                total = product + res[i + j + 1]
                res[i + j + 1] = total % 10
                res[i + j] += total // 10

        return "".join(map(str, res)).lstrip("0")
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
