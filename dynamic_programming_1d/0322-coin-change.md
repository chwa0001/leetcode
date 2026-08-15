---
title: "322. Coin Change"
leetcode_id: 322
difficulty: Medium
pattern: "Dynamic Programming 1D"
tags:
  - leetcode/medium
  - pattern/dynamic-programming-1d
  - google-interview
---

# 322. Coin Change

**Difficulty:** Medium  
**Pattern:** [[Dynamic Programming 1D]]  
**LeetCode:** https://leetcode.com/problems/coin-change/

## Core Idea

Use the **Dynamic Programming 1D** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Use DP where `dp[a]` is minimum coins needed for amount `a`.
2. Initialize `dp[0] = 0`, others infinity.
3. For each amount, try every coin.
4. If `a - coin` is reachable, update `dp[a]`.
5. Return -1 if target remains infinity.

## Complexity

Time: O(amount * number_of_coins). Space: O(amount).

## Final Python Code

```python
from typing import List

class Solution:
    def coinChange(self, coins: List[int], amount: int) -> int:
        inf = amount + 1
        dp = [inf] * (amount + 1)
        dp[0] = 0

        for a in range(1, amount + 1):
            for coin in coins:
                if a >= coin:
                    dp[a] = min(dp[a], dp[a - coin] + 1)

        return -1 if dp[amount] == inf else dp[amount]
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
