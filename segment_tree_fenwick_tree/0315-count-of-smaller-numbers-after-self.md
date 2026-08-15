---
title: "315. Count of Smaller Numbers After Self"
leetcode_id: 315
difficulty: Medium
pattern: "Segment Tree Fenwick Tree"
tags:
  - leetcode/medium
  - pattern/segment-tree-fenwick-tree
  - google-interview
---

# 315. Count of Smaller Numbers After Self

**Difficulty:** Medium  
**Pattern:** [[Segment Tree Fenwick Tree]]  
**LeetCode:** https://leetcode.com/problems/count-of-smaller-numbers-after-self/

## Core Idea

Use the **Segment Tree Fenwick Tree** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Coordinate-compress nums because values can be large/negative.
2. Scan from right to left.
3. For each number, query how many previous inserted numbers have compressed rank smaller than current.
4. Then add current number to Fenwick Tree.
5. Reverse/assign answers.

## Complexity

Time: O(n log n). Space: O(n).

## Final Python Code

```python
from typing import List

class Solution:
    def countSmaller(self, nums: List[int]) -> List[int]:
        ranks = {v: i + 1 for i, v in enumerate(sorted(set(nums)))}
        bit = [0] * (len(ranks) + 1)

        def add(i, delta):
            while i < len(bit):
                bit[i] += delta
                i += i & -i

        def query(i):
            total = 0
            while i > 0:
                total += bit[i]
                i -= i & -i
            return total

        res = []
        for x in reversed(nums):
            r = ranks[x]
            res.append(query(r - 1))
            add(r, 1)

        return res[::-1]
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
