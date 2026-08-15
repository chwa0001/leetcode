---
title: "54. Spiral Matrix"
leetcode_id: 54
difficulty: Medium
pattern: "Matrix Simulation"
tags:
  - leetcode/medium
  - pattern/matrix-simulation
  - google-interview
---

# 54. Spiral Matrix

**Difficulty:** Medium  
**Pattern:** [[Matrix Simulation]]  
**LeetCode:** https://leetcode.com/problems/spiral-matrix/

## Core Idea

Use the **Matrix Simulation** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Maintain four boundaries: top, bottom, left, right.
2. Traverse top row left to right, then increment top.
3. Traverse right column top to bottom, then decrement right.
4. If still valid, traverse bottom row right to left, then decrement bottom.
5. If still valid, traverse left column bottom to top, then increment left.
6. Repeat until boundaries cross.

## Complexity

Time: O(mn). Space: O(1) excluding output.

## Final Python Code

```python
from typing import List

class Solution:
    def spiralOrder(self, matrix: List[List[int]]) -> List[int]:
        res = []
        top, bottom = 0, len(matrix) - 1
        left, right = 0, len(matrix[0]) - 1

        while top <= bottom and left <= right:
            for c in range(left, right + 1):
                res.append(matrix[top][c])
            top += 1

            for r in range(top, bottom + 1):
                res.append(matrix[r][right])
            right -= 1

            if top <= bottom:
                for c in range(right, left - 1, -1):
                    res.append(matrix[bottom][c])
                bottom -= 1

            if left <= right:
                for r in range(bottom, top - 1, -1):
                    res.append(matrix[r][left])
                left += 1

        return res
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
