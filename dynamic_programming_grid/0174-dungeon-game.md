---
title: "174. Dungeon Game"
leetcode_id: 174
difficulty: Hard
pattern: "Dynamic Programming Grid"
tags:
  - leetcode/hard
  - pattern/dynamic-programming-grid
  - google-interview
---

# 174. Dungeon Game

**Difficulty:** Hard  
**Pattern:** [[Dynamic Programming Grid]]  
**LeetCode:** https://leetcode.com/problems/dungeon-game/

## Core Idea

Use the **Dynamic Programming Grid** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Work backward from princess cell.
2. `dp[r][c]` means minimum health needed before entering cell `(r,c)`.
3. From a cell, choose min required health of right/down next cell.
4. Current requirement is `max(1, next_need - dungeon[r][c])`.
5. Use sentinel infinity borders and set virtual cells right/down of princess to 1.

## Complexity

Time: O(mn). Space: O(mn), can be optimized to O(n).

## Final Python Code

```python
from typing import List

class Solution:
    def calculateMinimumHP(self, dungeon: List[List[int]]) -> int:
        rows, cols = len(dungeon), len(dungeon[0])
        inf = float("inf")
        dp = [[inf] * (cols + 1) for _ in range(rows + 1)]
        dp[rows][cols - 1] = 1
        dp[rows - 1][cols] = 1

        for r in range(rows - 1, -1, -1):
            for c in range(cols - 1, -1, -1):
                need = min(dp[r + 1][c], dp[r][c + 1]) - dungeon[r][c]
                dp[r][c] = max(1, need)

        return dp[0][0]
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
