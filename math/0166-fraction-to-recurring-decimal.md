---
title: "166. Fraction to Recurring Decimal"
leetcode_id: 166
difficulty: Medium
pattern: "Math"
tags:
  - leetcode/medium
  - pattern/math
  - google-interview
---

# 166. Fraction to Recurring Decimal

**Difficulty:** Medium  
**Pattern:** [[Math]]  
**LeetCode:** https://leetcode.com/problems/fraction-to-recurring-decimal/

## Core Idea

Use the **Math** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Handle sign first.
2. Use integer division for the non-decimal part.
3. For decimal part, repeatedly multiply remainder by 10.
4. Map each remainder to the position where it first appeared.
5. If a remainder repeats, insert parentheses around the repeating part.

## Complexity

Time: O(length of decimal cycle). Space: O(length of decimal cycle).

## Final Python Code

```python
class Solution:
    def fractionToDecimal(self, numerator: int, denominator: int) -> str:
        if numerator == 0:
            return "0"

        sign = "-" if (numerator < 0) ^ (denominator < 0) else ""
        n, d = abs(numerator), abs(denominator)

        integer = n // d
        rem = n % d
        if rem == 0:
            return sign + str(integer)

        res = [sign + str(integer), "."]
        seen = {}

        while rem:
            if rem in seen:
                idx = seen[rem]
                res.insert(idx, "(")
                res.append(")")
                break
            seen[rem] = len(res)
            rem *= 10
            res.append(str(rem // d))
            rem %= d

        return "".join(res)
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
