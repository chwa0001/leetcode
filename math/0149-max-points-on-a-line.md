---
title: "149. Max Points on a Line"
leetcode_id: 149
difficulty: Hard
pattern: "Math"
tags:
  - leetcode/hard
  - pattern/math
  - google-interview
---

# 149. Max Points on a Line

**Difficulty:** Hard  
**Pattern:** [[Math]]  
**LeetCode:** https://leetcode.com/problems/max-points-on-a-line/

## Core Idea

Use the **Math** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Fix one anchor point at a time.
2. For every other point, compute normalized slope using gcd.
3. Count identical slopes from the anchor.
4. Handle duplicate points separately if needed.
5. Best line through anchor is max slope count plus duplicates.
6. Return global maximum.

## Complexity

Time: O(n^2). Space: O(n).

## Final Python Code

```python
from typing import List
from collections import defaultdict
from math import gcd

class Solution:
    def maxPoints(self, points: List[List[int]]) -> int:
        n = len(points)
        if n <= 2:
            return n

        ans = 0

        for i in range(n):
            slopes = defaultdict(int)
            dup = 1
            x1, y1 = points[i]

            for j in range(i + 1, n):
                x2, y2 = points[j]
                dx, dy = x2 - x1, y2 - y1

                if dx == 0 and dy == 0:
                    dup += 1
                    continue

                g = gcd(dx, dy)
                dx //= g
                dy //= g

                if dx < 0:
                    dx, dy = -dx, -dy
                elif dx == 0:
                    dy = 1
                elif dy == 0:
                    dx = 1

                slopes[(dy, dx)] += 1

            ans = max(ans, dup + (max(slopes.values()) if slopes else 0))

        return ans
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
