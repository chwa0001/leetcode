---
title: "140. Word Break II"
leetcode_id: 140
difficulty: Hard
pattern: "Dynamic Programming 1D"
tags:
  - leetcode/hard
  - pattern/dynamic-programming-1d
  - google-interview
---

# 140. Word Break II

**Difficulty:** Hard  
**Pattern:** [[Dynamic Programming 1D]]  
**LeetCode:** https://leetcode.com/problems/word-break-ii/

## Core Idea

Use the **Dynamic Programming 1D** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Use DFS with memoization over start index.
2. At index `i`, try every word that matches `s[i:]`.
3. For each valid word, combine it with all sentences from the remaining suffix.
4. Memoize results for each index to avoid recomputation.
5. Base case: at end of string, return one empty sentence tail.

## Complexity

Time: exponential in output size, with memoized subproblems. Space: O(n + output size).

## Final Python Code

```python
from typing import List
from functools import lru_cache

class Solution:
    def wordBreak(self, s: str, wordDict: List[str]) -> List[str]:
        words = set(wordDict)

        @lru_cache(None)
        def dfs(i):
            if i == len(s):
                return [""]

            res = []
            for word in words:
                if s.startswith(word, i):
                    for tail in dfs(i + len(word)):
                        res.append(word if tail == "" else word + " " + tail)
            return res

        return dfs(0)
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
