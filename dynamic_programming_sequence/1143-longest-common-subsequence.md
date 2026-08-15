---
title: "1143. Longest Common Subsequence"
leetcode_id: 1143
difficulty: Medium
pattern: "Dynamic Programming Sequence"
tags:
  - leetcode/medium
  - pattern/dynamic-programming-sequence
  - google-interview
---

# 1143. Longest Common Subsequence

**Difficulty:** Medium  
**Pattern:** [[Dynamic Programming Sequence]]  
**LeetCode:** https://leetcode.com/problems/longest-common-subsequence/

## Core Idea

Use the **Dynamic Programming Sequence** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Use DP over prefixes of both strings.
2. `dp[i][j]` is LCS length of `text1[:i]` and `text2[:j]`.
3. If characters match, add 1 to diagonal.
4. Otherwise take max of top and left.
5. Use one-dimensional rolling DP for space optimization.

## Complexity

Time: O(mn). Space: O(n).

## Final Python Code

```python
class Solution:
    def longestCommonSubsequence(self, text1: str, text2: str) -> int:
        m, n = len(text1), len(text2)
        dp = [0] * (n + 1)

        for i in range(1, m + 1):
            prev_diag = 0
            for j in range(1, n + 1):
                temp = dp[j]
                if text1[i - 1] == text2[j - 1]:
                    dp[j] = prev_diag + 1
                else:
                    dp[j] = max(dp[j], dp[j - 1])
                prev_diag = temp

        return dp[n]
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
