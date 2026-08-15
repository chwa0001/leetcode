---
title: "525. Contiguous Array"
leetcode_id: 525
difficulty: Medium
pattern: "Prefix Sum Hash"
tags:
  - leetcode/medium
  - pattern/prefix-sum-hash
  - google-interview
---

# 525. Contiguous Array

**Difficulty:** Medium  
**Pattern:** [[Prefix Sum Hash]]  
**LeetCode:** https://leetcode.com/problems/contiguous-array/

## Core Idea

Use the **Prefix Sum Hash** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Convert 0 to -1 and 1 to +1.
2. A subarray with equal 0s and 1s has transformed sum 0.
3. Track first index where each prefix sum appears.
4. When the same prefix sum appears again, the subarray between them is balanced.
5. Maximize the length.

## Complexity

Time: O(n). Space: O(n).

## Final Python Code

```python
from typing import List

class Solution:
    def findMaxLength(self, nums: List[int]) -> int:
        first = {0: -1}
        cur = 0
        ans = 0

        for i, x in enumerate(nums):
            cur += 1 if x == 1 else -1
            if cur in first:
                ans = max(ans, i - first[cur])
            else:
                first[cur] = i

        return ans
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
