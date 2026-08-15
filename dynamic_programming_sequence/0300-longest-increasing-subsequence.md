---
title: "300. Longest Increasing Subsequence"
leetcode_id: 300
difficulty: Medium
pattern: "Dynamic Programming Sequence"
tags:
  - leetcode/medium
  - pattern/dynamic-programming-sequence
  - google-interview
---

# 300. Longest Increasing Subsequence

**Difficulty:** Medium  
**Pattern:** [[Dynamic Programming Sequence]]  
**LeetCode:** https://leetcode.com/problems/longest-increasing-subsequence/

## Core Idea

Use the **Dynamic Programming Sequence** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Use patience sorting.
2. `tails[i]` is the smallest possible tail value of an increasing subsequence of length `i+1`.
3. For each number, binary search its insertion position in `tails`.
4. Replace the first tail >= number.
5. Length of `tails` is the LIS length.

## Complexity

Time: O(n log n). Space: O(n).

## Final Python Code

```python
from typing import List
import bisect

class Solution:
    def lengthOfLIS(self, nums: List[int]) -> int:
        tails = []

        for x in nums:
            i = bisect.bisect_left(tails, x)
            if i == len(tails):
                tails.append(x)
            else:
                tails[i] = x

        return len(tails)
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
