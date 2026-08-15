---
title: "901. Online Stock Span"
leetcode_id: 901
difficulty: Medium
pattern: "Monotonic Stack Queue"
tags:
  - leetcode/medium
  - pattern/monotonic-stack-queue
  - google-interview
---

# 901. Online Stock Span

**Difficulty:** Medium  
**Pattern:** [[Monotonic Stack Queue]]  
**LeetCode:** https://leetcode.com/problems/online-stock-span/

## Core Idea

Use the **Monotonic Stack Queue** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Maintain a monotonic decreasing stack of `(price, span)`.
2. For a new price, merge spans from all previous prices `<= current price`.
3. Push the combined `(price, span)`.
4. Return the span.

## Complexity

Each next call: amortized O(1). Space: O(n).

## Final Python Code

```python
class StockSpanner:
    def __init__(self):
        self.stack = []

    def next(self, price: int) -> int:
        span = 1
        while self.stack and self.stack[-1][0] <= price:
            span += self.stack.pop()[1]
        self.stack.append((price, span))
        return span
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
