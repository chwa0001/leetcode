---
title: "715. Range Module"
leetcode_id: 715
difficulty: Hard
pattern: "Segment Tree Fenwick Tree"
tags:
  - leetcode/hard
  - pattern/segment-tree-fenwick-tree
  - google-interview
---

# 715. Range Module

**Difficulty:** Hard  
**Pattern:** [[Segment Tree Fenwick Tree]]  
**LeetCode:** https://leetcode.com/problems/range-module/

## Core Idea

Use the **Segment Tree Fenwick Tree** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Maintain a sorted list of disjoint intervals.
2. For addRange, merge all intervals that overlap/touch the new range.
3. For queryRange, find whether one stored interval fully covers the query.
4. For removeRange, split or trim intervals that overlap the removal range.
5. This list-based solution is concise and accepted for typical Python constraints, though tree-map is the conceptual optimal structure.

## Complexity

add/remove: O(n). query: O(log n). Space: O(n).

## Final Python Code

```python
import bisect

class RangeModule:
    def __init__(self):
        self.intervals = []

    def addRange(self, left: int, right: int) -> None:
        new = []
        placed = False

        for s, e in self.intervals:
            if e < left:
                new.append((s, e))
            elif right < s:
                if not placed:
                    new.append((left, right))
                    placed = True
                new.append((s, e))
            else:
                left = min(left, s)
                right = max(right, e)

        if not placed:
            new.append((left, right))
        self.intervals = new

    def queryRange(self, left: int, right: int) -> bool:
        i = bisect.bisect_right(self.intervals, (left, float("inf"))) - 1
        return i >= 0 and self.intervals[i][0] <= left and right <= self.intervals[i][1]

    def removeRange(self, left: int, right: int) -> None:
        new = []
        for s, e in self.intervals:
            if e <= left or right <= s:
                new.append((s, e))
            else:
                if s < left:
                    new.append((s, left))
                if right < e:
                    new.append((right, e))
        self.intervals = new
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
