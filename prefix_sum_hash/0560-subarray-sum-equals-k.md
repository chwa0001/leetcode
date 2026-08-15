---
title: "560. Subarray Sum Equals K"
leetcode_id: 560
difficulty: Medium
pattern: "Prefix Sum Hash"
tags:
  - leetcode/medium
  - pattern/prefix-sum-hash
  - google-interview
---

# 560. Subarray Sum Equals K

**Difficulty:** Medium  
**Pattern:** [[Prefix Sum Hash]]  
**LeetCode:** https://leetcode.com/problems/subarray-sum-equals-k/

## Core Idea

Use the **Prefix Sum Hash** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Use prefix sums: subarray sum `i..j` equals `prefix[j] - prefix[i-1]`.
2. For current prefix sum `cur`, need a previous prefix `cur - k`.
3. Store frequency of prefix sums in a hashmap.
4. Initialize `{0: 1}` to count subarrays starting at index 0.

## Complexity

Time: O(n). Space: O(n).

## Final Python Code

```python
from typing import List
from collections import defaultdict

class Solution:
    def subarraySum(self, nums: List[int], k: int) -> int:
        count = defaultdict(int)
        count[0] = 1
        cur = 0
        ans = 0

        for x in nums:
            cur += x
            ans += count[cur - k]
            count[cur] += 1

        return ans
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
