---
title: "62. Unique Paths"
leetcode_id: 62
difficulty: Medium
pattern: "Dynamic Programming Grid"
tags:
  - leetcode/medium
  - pattern/dynamic-programming-grid
  - google-interview
---

# 62. Unique Paths

**Difficulty:** Medium  
**Pattern:** [[Dynamic Programming Grid]]  
**LeetCode:** https://leetcode.com/problems/unique-paths/

## Core Idea

Use the **Dynamic Programming Grid** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Robot can only come from top or left.
2. Use one-dimensional DP over columns.
3. Initialize all columns as 1 for the first row.
4. For each cell, `dp[c] += dp[c-1]`.
5. Final answer is bottom-right DP value.

## Complexity

Time: O(mn). Space: O(n).

## Final Python Code

```python
class Solution:
    def uniquePaths(self, m: int, n: int) -> int:
        dp = [1] * n

        for _ in range(1, m):
            for c in range(1, n):
                dp[c] += dp[c - 1]

        return dp[-1]
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
