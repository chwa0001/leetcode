---
title: "57. Insert Interval"
leetcode_id: 57
difficulty: Medium
pattern: "Intervals"
tags:
  - leetcode/medium
  - pattern/intervals
  - google-interview
---

# 57. Insert Interval

**Difficulty:** Medium  
**Pattern:** [[Intervals]]  
**LeetCode:** https://leetcode.com/problems/insert-interval/

## Core Idea

Use the **Intervals** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Add all intervals ending before new interval starts.
2. Merge all intervals overlapping the new interval.
3. Append the merged new interval.
4. Append all intervals starting after new interval ends.

## Complexity

Time: O(n). Space: O(n) for output.

## Final Python Code

```python
from typing import List

class Solution:
    def insert(self, intervals: List[List[int]], newInterval: List[int]) -> List[List[int]]:
        res = []
        i = 0
        n = len(intervals)
        start, end = newInterval

        while i < n and intervals[i][1] < start:
            res.append(intervals[i])
            i += 1

        while i < n and intervals[i][0] <= end:
            start = min(start, intervals[i][0])
            end = max(end, intervals[i][1])
            i += 1

        res.append([start, end])

        while i < n:
            res.append(intervals[i])
            i += 1

        return res
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
