---
title: "516. Longest Palindromic Subsequence"
leetcode_id: 516
difficulty: Medium
pattern: "Dynamic Programming Sequence"
tags:
  - leetcode/medium
  - pattern/dynamic-programming-sequence
  - google-interview
---

# 516. Longest Palindromic Subsequence

**Difficulty:** Medium  
**Pattern:** [[Dynamic Programming Sequence]]  
**LeetCode:** https://leetcode.com/problems/longest-palindromic-subsequence/

## Core Idea

Use the **Dynamic Programming Sequence** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Use interval DP.
2. `dp[i][j]` is longest palindromic subsequence in `s[i:j+1]`.
3. Single characters have length 1.
4. If ends match, answer is `dp[i+1][j-1] + 2`.
5. Otherwise take max of removing left or right end.
6. Fill intervals from shorter to longer, or iterate `i` backward.

## Complexity

Time: O(n^2). Space: O(n^2).

## Final Python Code

```python
class Solution:
    def longestPalindromeSubseq(self, s: str) -> int:
        n = len(s)
        dp = [[0] * n for _ in range(n)]

        for i in range(n - 1, -1, -1):
            dp[i][i] = 1
            for j in range(i + 1, n):
                if s[i] == s[j]:
                    dp[i][j] = dp[i + 1][j - 1] + 2
                else:
                    dp[i][j] = max(dp[i + 1][j], dp[i][j - 1])

        return dp[0][n - 1]
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
