---
title: "139. Word Break"
leetcode_id: 139
difficulty: Medium
pattern: "Dynamic Programming 1D"
tags:
  - leetcode/medium
  - pattern/dynamic-programming-1d
  - google-interview
---

# 139. Word Break

**Difficulty:** Medium  
**Pattern:** [[Dynamic Programming 1D]]  
**LeetCode:** https://leetcode.com/problems/word-break/

## Core Idea

Use the **Dynamic Programming 1D** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Use DP where `dp[i]` means `s[:i]` can be segmented.
2. Initialize `dp[0] = True`.
3. For each end index, try every start index.
4. If `dp[start]` is true and `s[start:end]` is in dictionary, mark `dp[end]` true.
5. Return `dp[len(s)]`.

## Complexity

Time: O(n^3) in Python slicing worst case; often accepted. Space: O(n + dictionary size).

## Final Python Code

```python
from typing import List

class Solution:
    def wordBreak(self, s: str, wordDict: List[str]) -> bool:
        words = set(wordDict)
        dp = [False] * (len(s) + 1)
        dp[0] = True

        for end in range(1, len(s) + 1):
            for start in range(end):
                if dp[start] and s[start:end] in words:
                    dp[end] = True
                    break

        return dp[-1]
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
