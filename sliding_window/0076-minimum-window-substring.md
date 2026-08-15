---
title: "76. Minimum Window Substring"
leetcode_id: 76
difficulty: Hard
pattern: "Sliding Window"
tags:
  - leetcode/hard
  - pattern/sliding-window
  - google-interview
---

# 76. Minimum Window Substring

**Difficulty:** Hard  
**Pattern:** [[Sliding Window]]  
**LeetCode:** https://leetcode.com/problems/minimum-window-substring/

## Core Idea

Use the **Sliding Window** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Use a variable-size sliding window.
2. Count required characters from `t`.
3. Expand `right` until all required characters are satisfied.
4. Then shrink `left` while the window remains valid.
5. Track the shortest valid window.
6. Use `formed == required` to avoid repeatedly scanning all counts.

## Complexity

Time: O(|s| + |t|). Space: O(|s| + |t|) in worst case.

## Final Python Code

```python
from collections import Counter, defaultdict

class Solution:
    def minWindow(self, s: str, t: str) -> str:
        if not t or not s:
            return ""

        need = Counter(t)
        required = len(need)
        formed = 0
        window = defaultdict(int)
        left = 0
        best_len = float("inf")
        best = (0, 0)

        for right, ch in enumerate(s):
            window[ch] += 1
            if ch in need and window[ch] == need[ch]:
                formed += 1

            while formed == required:
                if right - left + 1 < best_len:
                    best_len = right - left + 1
                    best = (left, right)

                left_ch = s[left]
                window[left_ch] -= 1
                if left_ch in need and window[left_ch] < need[left_ch]:
                    formed -= 1
                left += 1

        return "" if best_len == float("inf") else s[best[0]:best[1] + 1]
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
