---
title: "752. Open the Lock"
leetcode_id: 752
difficulty: Medium
pattern: "BFS"
tags:
  - leetcode/medium
  - pattern/bfs
  - google-interview
---

# 752. Open the Lock

**Difficulty:** Medium  
**Pattern:** [[BFS]]  
**LeetCode:** https://leetcode.com/problems/open-the-lock/

## Core Idea

Use the **BFS** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Model each lock state as a graph node.
2. From one state, generate 8 neighbors by rotating each wheel up or down.
3. Use BFS from `'0000'` to find shortest turns.
4. Use a dead set to block invalid states.
5. Use a visited set to avoid cycles.

## Complexity

Time: O(10^4). Space: O(10^4).

## Final Python Code

```python
from typing import List
from collections import deque

class Solution:
    def openLock(self, deadends: List[str], target: str) -> int:
        dead = set(deadends)
        if "0000" in dead:
            return -1

        def neighbors(state):
            for i, ch in enumerate(state):
                d = int(ch)
                for move in (-1, 1):
                    nd = (d + move) % 10
                    yield state[:i] + str(nd) + state[i+1:]

        q = deque([("0000", 0)])
        visited = {"0000"}

        while q:
            state, steps = q.popleft()
            if state == target:
                return steps
            for nxt in neighbors(state):
                if nxt not in dead and nxt not in visited:
                    visited.add(nxt)
                    q.append((nxt, steps + 1))

        return -1
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
