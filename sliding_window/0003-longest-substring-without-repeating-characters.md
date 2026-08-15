---
title: "3. Longest Substring Without Repeating Characters"
leetcode_id: 3
difficulty: Medium
pattern: "Sliding Window"
tags:
  - leetcode/medium
  - pattern/sliding-window
  - google-interview
---

# 3. Longest Substring Without Repeating Characters

**Difficulty:** Medium  
**Pattern:** [[Sliding Window]]  
**LeetCode:** https://leetcode.com/problems/longest-substring-without-repeating-characters/

## Core Idea

Use the **Sliding Window** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Use a sliding window `[left, right]` with no duplicate characters.
2. Store the most recent index of each character.
3. When the right character was seen inside the current window, move `left` to one past that old index.
4. Update the answer after each right expansion.

## Complexity

Time: O(n). Space: O(min(n, charset)).

## Final Python Code

```python
class Solution:
    def lengthOfLongestSubstring(self, s: str) -> int:
        last_seen = {}
        left = 0
        ans = 0

        for right, ch in enumerate(s):
            if ch in last_seen and last_seen[ch] >= left:
                left = last_seen[ch] + 1
            last_seen[ch] = right
            ans = max(ans, right - left + 1)

        return ans
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
