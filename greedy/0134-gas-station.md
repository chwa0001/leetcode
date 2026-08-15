---
title: "134. Gas Station"
leetcode_id: 134
difficulty: Medium
pattern: "Greedy"
tags:
  - leetcode/medium
  - pattern/greedy
  - google-interview
---

# 134. Gas Station

**Difficulty:** Medium  
**Pattern:** [[Greedy]]  
**LeetCode:** https://leetcode.com/problems/gas-station/

## Core Idea

Use the **Greedy** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. If total gas is less than total cost, no solution exists.
2. Otherwise there is a unique valid start.
3. Scan stations accumulating current tank.
4. When tank becomes negative, no station in current segment can be start.
5. Reset start to next station and tank to 0.

## Complexity

Time: O(n). Space: O(1).

## Final Python Code

```python
from typing import List

class Solution:
    def canCompleteCircuit(self, gas: List[int], cost: List[int]) -> int:
        if sum(gas) < sum(cost):
            return -1

        start = 0
        tank = 0

        for i in range(len(gas)):
            tank += gas[i] - cost[i]
            if tank < 0:
                start = i + 1
                tank = 0

        return start
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
