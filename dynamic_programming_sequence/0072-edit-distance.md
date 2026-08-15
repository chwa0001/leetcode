---
title: "72. Edit Distance"
leetcode_id: 72
difficulty: Hard
pattern: "Dynamic Programming Sequence"
tags:
  - leetcode/hard
  - pattern/dynamic-programming-sequence
  - google-interview
---

# 72. Edit Distance

**Difficulty:** Hard  
**Pattern:** [[Dynamic Programming Sequence]]  
**LeetCode:** https://leetcode.com/problems/edit-distance/

## Core Idea

Use the **Dynamic Programming Sequence** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Use DP over prefixes of word1 and word2.
2. `dp[i][j]` is minimum operations to convert first `i` chars to first `j` chars.
3. Base cases: converting to/from empty string.
4. If characters match, no new operation is needed.
5. Otherwise use 1 + min(insert, delete, replace).
6. Optimize to one row if desired.

## Complexity

Time: O(mn). Space: O(n).

## Final Python Code

```python
class Solution:
    def minDistance(self, word1: str, word2: str) -> int:
        m, n = len(word1), len(word2)
        dp = list(range(n + 1))

        for i in range(1, m + 1):
            prev_diag = dp[0]
            dp[0] = i
            for j in range(1, n + 1):
                temp = dp[j]
                if word1[i - 1] == word2[j - 1]:
                    dp[j] = prev_diag
                else:
                    dp[j] = 1 + min(dp[j], dp[j - 1], prev_diag)
                prev_diag = temp

        return dp[n]
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
