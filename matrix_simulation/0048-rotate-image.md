---
title: "48. Rotate Image"
leetcode_id: 48
difficulty: Medium
pattern: "Matrix Simulation"
tags:
  - leetcode/medium
  - pattern/matrix-simulation
  - google-interview
---

# 48. Rotate Image

**Difficulty:** Medium  
**Pattern:** [[Matrix Simulation]]  
**LeetCode:** https://leetcode.com/problems/rotate-image/

## Core Idea

Use the **Matrix Simulation** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Rotate 90 degrees clockwise in-place.
2. First transpose the matrix across the main diagonal.
3. Then reverse each row.
4. This avoids extra matrix allocation.

## Complexity

Time: O(n^2). Space: O(1).

## Final Python Code

```python
from typing import List

class Solution:
    def rotate(self, matrix: List[List[int]]) -> None:
        n = len(matrix)

        for r in range(n):
            for c in range(r + 1, n):
                matrix[r][c], matrix[c][r] = matrix[c][r], matrix[r][c]

        for row in matrix:
            row.reverse()
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
