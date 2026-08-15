---
title: "438. Find All Anagrams in a String"
leetcode_id: 438
difficulty: Medium
pattern: "Sliding Window"
tags:
  - leetcode/medium
  - pattern/sliding-window
  - google-interview
---

# 438. Find All Anagrams in a String

**Difficulty:** Medium  
**Pattern:** [[Sliding Window]]  
**LeetCode:** https://leetcode.com/problems/find-all-anagrams-in-a-string/

## Core Idea

Use the **Sliding Window** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Use a fixed-size window of length `len(p)`.
2. Count characters in `p` and in the current window.
3. Slide one character at a time: add right char, remove left char.
4. Whenever window count equals target count, record the left index.

## Complexity

Time: O(n * alphabet comparison), effectively O(n) for lowercase English. Space: O(1) alphabet.

## Final Python Code

```python
from typing import List
from collections import Counter

class Solution:
    def findAnagrams(self, s: str, p: str) -> List[int]:
        need = Counter(p)
        window = Counter()
        res = []
        k = len(p)

        for right, ch in enumerate(s):
            window[ch] += 1
            if right >= k:
                left_ch = s[right - k]
                window[left_ch] -= 1
                if window[left_ch] == 0:
                    del window[left_ch]
            if window == need:
                res.append(right - k + 1)
        return res
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
