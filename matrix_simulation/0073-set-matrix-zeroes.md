---
title: "73. Set Matrix Zeroes"
leetcode_id: 73
difficulty: Medium
pattern: "Matrix Simulation"
tags:
  - leetcode/medium
  - pattern/matrix-simulation
  - google-interview
---

# 73. Set Matrix Zeroes

**Difficulty:** Medium  
**Pattern:** [[Matrix Simulation]]  
**LeetCode:** https://leetcode.com/problems/set-matrix-zeroes/

## Core Idea

Use the **Matrix Simulation** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Use first row and first column as marker storage.
2. First check whether original first row/column need to be zeroed.
3. For every zero inside the matrix, mark its row and column.
4. Use markers to zero inner cells.
5. Finally zero first row/column if needed.

## Complexity

Time: O(mn). Space: O(1).

## Final Python Code

```python
from typing import List

class Solution:
    def setZeroes(self, matrix: List[List[int]]) -> None:
        rows, cols = len(matrix), len(matrix[0])
        first_row_zero = any(matrix[0][c] == 0 for c in range(cols))
        first_col_zero = any(matrix[r][0] == 0 for r in range(rows))

        for r in range(1, rows):
            for c in range(1, cols):
                if matrix[r][c] == 0:
                    matrix[r][0] = 0
                    matrix[0][c] = 0

        for r in range(1, rows):
            for c in range(1, cols):
                if matrix[r][0] == 0 or matrix[0][c] == 0:
                    matrix[r][c] = 0

        if first_row_zero:
            for c in range(cols):
                matrix[0][c] = 0

        if first_col_zero:
            for r in range(rows):
                matrix[r][0] = 0
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
