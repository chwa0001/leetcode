---
title: "410. Split Array Largest Sum"
leetcode_id: 410
difficulty: Hard
pattern: "Binary Search"
tags:
  - leetcode/hard
  - pattern/binary-search
  - google-interview
---

# 410. Split Array Largest Sum

**Difficulty:** Hard  
**Pattern:** [[Binary Search]]  
**LeetCode:** https://leetcode.com/problems/split-array-largest-sum/

## Core Idea

Use the **Binary Search** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Binary search the minimized maximum subarray sum.
2. Lower bound is `max(nums)` because every number must fit.
3. Upper bound is `sum(nums)` if we use one group.
4. For a candidate limit, greedily count how many subarrays are needed.
5. If needed subarrays <= k, the limit works; try smaller.
6. Otherwise increase the limit.

## Complexity

Time: O(n log sum(nums)). Space: O(1).

## Final Python Code

```python
from typing import List

class Solution:
    def splitArray(self, nums: List[int], k: int) -> int:
        def can_split(limit: int) -> bool:
            groups = 1
            cur = 0
            for x in nums:
                if cur + x > limit:
                    groups += 1
                    cur = x
                else:
                    cur += x
            return groups <= k

        left, right = max(nums), sum(nums)
        while left < right:
            mid = (left + right) // 2
            if can_split(mid):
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
