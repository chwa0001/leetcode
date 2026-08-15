---
title: "729. My Calendar I"
leetcode_id: 729
difficulty: Medium
pattern: "Segment Tree Fenwick Tree"
tags:
  - leetcode/medium
  - pattern/segment-tree-fenwick-tree
  - google-interview
---

# 729. My Calendar I

**Difficulty:** Medium  
**Pattern:** [[Segment Tree Fenwick Tree]]  
**LeetCode:** https://leetcode.com/problems/my-calendar-i/

## Core Idea

Use the **Segment Tree Fenwick Tree** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. For one booking, conflict exists if an existing interval overlaps it.
2. Two half-open intervals `[s,e)` and `[a,b)` overlap when `s < b and a < e`.
3. Store accepted bookings.
4. Before adding a new booking, scan all existing bookings.
5. If no conflict, append and return true.

## Complexity

book: O(n). Space: O(n).

## Final Python Code

```python
class MyCalendar:
    def __init__(self):
        self.events = []

    def book(self, startTime: int, endTime: int) -> bool:
        for s, e in self.events:
            if startTime < e and s < endTime:
                return False
        self.events.append((startTime, endTime))
        return True
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
