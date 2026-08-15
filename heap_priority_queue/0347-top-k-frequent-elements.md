---
title: "347. Top K Frequent Elements"
leetcode_id: 347
difficulty: Medium
pattern: "Heap Priority Queue"
tags:
  - leetcode/medium
  - pattern/heap-priority-queue
  - google-interview
---

# 347. Top K Frequent Elements

**Difficulty:** Medium  
**Pattern:** [[Heap Priority Queue]]  
**LeetCode:** https://leetcode.com/problems/top-k-frequent-elements/

## Core Idea

Use the **Heap Priority Queue** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Count each number's frequency.
2. Use a heap or bucket sort.
3. Optimal linear approach: bucket numbers by frequency.
4. Scan buckets from high frequency to low until k elements are collected.

## Complexity

Time: O(n). Space: O(n).

## Final Python Code

```python
from typing import List
from collections import Counter

class Solution:
    def topKFrequent(self, nums: List[int], k: int) -> List[int]:
        count = Counter(nums)
        buckets = [[] for _ in range(len(nums) + 1)]

        for num, freq in count.items():
            buckets[freq].append(num)

        res = []
        for freq in range(len(buckets) - 1, 0, -1):
            for num in buckets[freq]:
                res.append(num)
                if len(res) == k:
                    return res
        return res
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
