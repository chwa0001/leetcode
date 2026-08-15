---
title: "567. Permutation in String"
leetcode_id: 567
difficulty: Medium
pattern: "Sliding Window"
tags:
  - leetcode/medium
  - pattern/sliding-window
  - google-interview
---

# 567. Permutation in String

**Difficulty:** Medium  
**Pattern:** [[Sliding Window]]  
**LeetCode:** https://leetcode.com/problems/permutation-in-string/

## Core Idea

Use the **Sliding Window** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. This is an anagram existence check with fixed window length `len(s1)`.
2. Count needed characters from `s1`.
3. Maintain a rolling count for a window in `s2`.
4. After each full-size window, compare counts.
5. Return True when a match appears.

## Complexity

Time: O(n) for fixed alphabet. Space: O(1) alphabet.

## Final Python Code

```python
from collections import Counter

class Solution:
    def checkInclusion(self, s1: str, s2: str) -> bool:
        k = len(s1)
        if k > len(s2):
            return False

        need = Counter(s1)
        window = Counter()

        for right, ch in enumerate(s2):
            window[ch] += 1
            if right >= k:
                left_ch = s2[right - k]
                window[left_ch] -= 1
                if window[left_ch] == 0:
                    del window[left_ch]
            if window == need:
                return True

        return False
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
