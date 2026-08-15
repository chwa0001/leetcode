---
title: "56. Merge Intervals"
leetcode_id: 56
difficulty: Medium
pattern: "Intervals"
tags:
  - leetcode/medium
  - pattern/intervals
  - google-interview
---

# 56. Merge Intervals

**Difficulty:** Medium  
**Pattern:** [[Intervals]]  
**LeetCode:** https://leetcode.com/problems/merge-intervals/

## Core Idea

Use the **Intervals** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Sort intervals by start.
2. Keep a result list of non-overlapping intervals.
3. If current interval starts after the last result ends, append it.
4. Otherwise merge by extending the last result's end.

## Complexity

Time: O(n log n). Space: O(n) for output.

## Final Python Code

```python
from typing import List

class Solution:
    def merge(self, intervals: List[List[int]]) -> List[List[int]]:
        intervals.sort(key=lambda x: x[0])
        res = []

        for s, e in intervals:
            if not res or s > res[-1][1]:
                res.append([s, e])
            else:
                res[-1][1] = max(res[-1][1], e)

        return res
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
