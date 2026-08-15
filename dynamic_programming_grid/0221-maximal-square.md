---
title: "221. Maximal Square"
leetcode_id: 221
difficulty: Medium
pattern: "Dynamic Programming Grid"
tags:
  - leetcode/medium
  - pattern/dynamic-programming-grid
  - google-interview
---

# 221. Maximal Square

**Difficulty:** Medium  
**Pattern:** [[Dynamic Programming Grid]]  
**LeetCode:** https://leetcode.com/problems/maximal-square/

## Core Idea

Use the **Dynamic Programming Grid** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Let `dp[r][c]` be the side length of the largest square ending at cell `(r,c)`.
2. If matrix cell is `1`, side length is `1 + min(top, left, top-left)`.
3. Use a one-dimensional DP plus a variable for top-left previous value.
4. Track the largest side and return side squared.

## Complexity

Time: O(mn). Space: O(n).

## Final Python Code

```python
from typing import List

class Solution:
    def maximalSquare(self, matrix: List[List[str]]) -> int:
        rows, cols = len(matrix), len(matrix[0])
        dp = [0] * (cols + 1)
        max_side = 0

        for r in range(1, rows + 1):
            prev_diag = 0
            for c in range(1, cols + 1):
                temp = dp[c]
                if matrix[r - 1][c - 1] == "1":
                    dp[c] = 1 + min(dp[c], dp[c - 1], prev_diag)
                    max_side = max(max_side, dp[c])
                else:
                    dp[c] = 0
                prev_diag = temp

        return max_side * max_side
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
