---
title: "759. Employee Free Time"
leetcode_id: 759
difficulty: Hard
pattern: "Intervals"
tags:
  - leetcode/hard
  - pattern/intervals
  - google-interview
---

# 759. Employee Free Time

**Difficulty:** Hard  
**Pattern:** [[Intervals]]  
**LeetCode:** https://leetcode.com/problems/employee-free-time/

## Core Idea

Use the **Intervals** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Flatten all employees' busy intervals.
2. Sort by start time.
3. Merge busy intervals while detecting gaps.
4. Whenever next interval starts after current merged end, that gap is common free time.
5. Return the gaps as Interval objects.

## Complexity

Time: O(n log n). Space: O(n).

## Final Python Code

```python
# Definition for an Interval:
# class Interval:
#     def __init__(self, start: int = None, end: int = None):
#         self.start = start
#         self.end = end

from typing import List

class Solution:
    def employeeFreeTime(self, schedule: '[[Interval]]') -> '[Interval]':
        intervals = [iv for employee in schedule for iv in employee]
        intervals.sort(key=lambda x: x.start)

        res = []
        cur_end = intervals[0].end

        for iv in intervals[1:]:
            if iv.start > cur_end:
                res.append(Interval(cur_end, iv.start))
                cur_end = iv.end
            else:
                cur_end = max(cur_end, iv.end)

        return res
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
