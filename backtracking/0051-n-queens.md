---
title: "51. N-Queens"
leetcode_id: 51
difficulty: Hard
pattern: "Backtracking"
tags:
  - leetcode/hard
  - pattern/backtracking
  - google-interview
---

# 51. N-Queens

**Difficulty:** Hard  
**Pattern:** [[Backtracking]]  
**LeetCode:** https://leetcode.com/problems/n-queens/

## Core Idea

Use the **Backtracking** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Place queens row by row.
2. Track occupied columns, diagonals `row - col`, and anti-diagonals `row + col`.
3. For each row, try all columns that are not attacked.
4. Place queen, recurse to next row, then remove queen.
5. When row equals n, convert board to strings.

## Complexity

Time: O(n!). Space: O(n^2) for board plus O(n) sets.

## Final Python Code

```python
from typing import List

class Solution:
    def solveNQueens(self, n: int) -> List[List[str]]:
        res = []
        board = [["."] * n for _ in range(n)]
        cols, diag, anti = set(), set(), set()

        def backtrack(r):
            if r == n:
                res.append(["".join(row) for row in board])
                return

            for c in range(n):
                if c in cols or r - c in diag or r + c in anti:
                    continue
                cols.add(c)
                diag.add(r - c)
                anti.add(r + c)
                board[r][c] = "Q"

                backtrack(r + 1)

                board[r][c] = "."
                cols.remove(c)
                diag.remove(r - c)
                anti.remove(r + c)

        backtrack(0)
        return res
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
