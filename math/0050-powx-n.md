---
title: "50. Pow(x, n)"
leetcode_id: 50
difficulty: Medium
pattern: "Math"
tags:
  - leetcode/medium
  - pattern/math
  - google-interview
---

# 50. Pow(x, n)

**Difficulty:** Medium  
**Pattern:** [[Math]]  
**LeetCode:** https://leetcode.com/problems/powx-n/

## Core Idea

Use the **Math** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Use fast exponentiation.
2. If exponent is negative, invert x and make n positive.
3. Repeatedly square base.
4. When current exponent bit is 1, multiply result by base.
5. Shift exponent right until zero.

## Complexity

Time: O(log n). Space: O(1).

## Final Python Code

```python
class Solution:
    def myPow(self, x: float, n: int) -> float:
        if n < 0:
            x = 1 / x
            n = -n

        ans = 1.0
        while n:
            if n & 1:
                ans *= x
            x *= x
            n >>= 1

        return ans
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
