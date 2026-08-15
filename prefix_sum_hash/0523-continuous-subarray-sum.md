---
title: "523. Continuous Subarray Sum"
leetcode_id: 523
difficulty: Medium
pattern: "Prefix Sum Hash"
tags:
  - leetcode/medium
  - pattern/prefix-sum-hash
  - google-interview
---

# 523. Continuous Subarray Sum

**Difficulty:** Medium  
**Pattern:** [[Prefix Sum Hash]]  
**LeetCode:** https://leetcode.com/problems/continuous-subarray-sum/

## Core Idea

Use the **Prefix Sum Hash** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Use prefix sum modulo `k`.
2. If two prefix sums have the same remainder, their difference is divisible by `k`.
3. Store the earliest index for each remainder.
4. A valid subarray must have length at least 2.
5. Special handling is naturally covered because constraints have nonzero `k` on LeetCode's current version.

## Complexity

Time: O(n). Space: O(min(n, k)).

## Final Python Code

```python
from typing import List

class Solution:
    def checkSubarraySum(self, nums: List[int], k: int) -> bool:
        first = {0: -1}
        cur = 0

        for i, x in enumerate(nums):
            cur = (cur + x) % k
            if cur in first:
                if i - first[cur] >= 2:
                    return True
            else:
                first[cur] = i

        return False
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
