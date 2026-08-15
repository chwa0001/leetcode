---
title: "862. Shortest Subarray with Sum at Least K"
leetcode_id: 862
difficulty: Hard
pattern: "Prefix Sum Hash"
tags:
  - leetcode/hard
  - pattern/prefix-sum-hash
  - google-interview
---

# 862. Shortest Subarray with Sum at Least K

**Difficulty:** Hard  
**Pattern:** [[Prefix Sum Hash]]  
**LeetCode:** https://leetcode.com/problems/shortest-subarray-with-sum-at-least-k/

## Core Idea

Use the **Prefix Sum Hash** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Use prefix sums and a monotonic deque of prefix indices.
2. For current prefix `P[i]`, while `P[i] - P[deque[0]] >= k`, update answer and pop front.
3. Maintain increasing prefix sums in deque; larger previous prefix sums are worse.
4. While the back prefix is >= current prefix, pop it.
5. Append current index.

## Complexity

Time: O(n). Space: O(n).

## Final Python Code

```python
from typing import List
from collections import deque

class Solution:
    def shortestSubarray(self, nums: List[int], k: int) -> int:
        prefix = [0]
        for x in nums:
            prefix.append(prefix[-1] + x)

        dq = deque()
        ans = float("inf")

        for i, cur in enumerate(prefix):
            while dq and cur - prefix[dq[0]] >= k:
                ans = min(ans, i - dq.popleft())
            while dq and prefix[dq[-1]] >= cur:
                dq.pop()
            dq.append(i)

        return -1 if ans == float("inf") else ans
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
