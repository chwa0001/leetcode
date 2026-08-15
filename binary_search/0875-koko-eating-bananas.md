---
title: "875. Koko Eating Bananas"
leetcode_id: 875
difficulty: Medium
pattern: "Binary Search"
tags:
  - leetcode/medium
  - pattern/binary-search
  - google-interview
---

# 875. Koko Eating Bananas

**Difficulty:** Medium  
**Pattern:** [[Binary Search]]  
**LeetCode:** https://leetcode.com/problems/koko-eating-bananas/

## Core Idea

Use the **Binary Search** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. The answer is a speed `k`, not an index, so binary search the answer space.
2. Minimum speed is 1; maximum speed is `max(piles)`.
3. For a candidate speed, compute total hours using ceiling division.
4. If total hours <= h, speed is feasible, so try smaller.
5. Otherwise increase the speed.

## Complexity

Time: O(n log max(piles)). Space: O(1).

## Final Python Code

```python
from typing import List
import math

class Solution:
    def minEatingSpeed(self, piles: List[int], h: int) -> int:
        left, right = 1, max(piles)
        while left < right:
            mid = (left + right) // 2
            hours = sum((p + mid - 1) // mid for p in piles)
            if hours <= h:
                right = mid
            else:
                left = mid + 1
        return left
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
