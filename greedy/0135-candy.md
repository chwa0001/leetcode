---
title: "135. Candy"
leetcode_id: 135
difficulty: Hard
pattern: "Greedy"
tags:
  - leetcode/hard
  - pattern/greedy
  - google-interview
---

# 135. Candy

**Difficulty:** Hard  
**Pattern:** [[Greedy]]  
**LeetCode:** https://leetcode.com/problems/candy/

## Core Idea

Use the **Greedy** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Each child needs at least one candy.
2. Left-to-right pass enforces higher rating than left neighbor.
3. Right-to-left pass enforces higher rating than right neighbor.
4. Take max requirement from both directions.
5. Sum candies.

## Complexity

Time: O(n). Space: O(n).

## Final Python Code

```python
from typing import List

class Solution:
    def candy(self, ratings: List[int]) -> int:
        n = len(ratings)
        candies = [1] * n

        for i in range(1, n):
            if ratings[i] > ratings[i - 1]:
                candies[i] = candies[i - 1] + 1

        for i in range(n - 2, -1, -1):
            if ratings[i] > ratings[i + 1]:
                candies[i] = max(candies[i], candies[i + 1] + 1)

        return sum(candies)
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
