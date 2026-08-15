---
title: "253. Meeting Rooms II"
leetcode_id: 253
difficulty: Medium
pattern: "Intervals"
tags:
  - leetcode/medium
  - pattern/intervals
  - google-interview
---

# 253. Meeting Rooms II

**Difficulty:** Medium  
**Pattern:** [[Intervals]]  
**LeetCode:** https://leetcode.com/problems/meeting-rooms-ii/

## Core Idea

Use the **Intervals** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Sort start times and end times separately.
2. Scan starts in chronological order.
3. If next meeting starts before earliest ending meeting ends, need a new room.
4. Otherwise reuse the room by advancing the end pointer.
5. Track maximum rooms used.

## Complexity

Time: O(n log n). Space: O(n).

## Final Python Code

```python
from typing import List

class Solution:
    def minMeetingRooms(self, intervals: List[List[int]]) -> int:
        starts = sorted(i[0] for i in intervals)
        ends = sorted(i[1] for i in intervals)

        rooms = 0
        end_ptr = 0

        for s in starts:
            if s < ends[end_ptr]:
                rooms += 1
            else:
                end_ptr += 1

        return rooms
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
