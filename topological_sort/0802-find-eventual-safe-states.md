---
title: "802. Find Eventual Safe States"
leetcode_id: 802
difficulty: Medium
pattern: "Topological Sort"
tags:
  - leetcode/medium
  - pattern/topological-sort
  - google-interview
---

# 802. Find Eventual Safe States

**Difficulty:** Medium  
**Pattern:** [[Topological Sort]]  
**LeetCode:** https://leetcode.com/problems/find-eventual-safe-states/

## Core Idea

Use the **Topological Sort** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Reverse the graph.
2. A terminal node has outdegree 0 and is safe.
3. Use topological BFS from terminal nodes.
4. When all outgoing edges of a node lead to safe nodes, it becomes safe.
5. Return safe nodes sorted increasingly.

## Complexity

Time: O(V + E). Space: O(V + E).

## Final Python Code

```python
from typing import List
from collections import deque

class Solution:
    def eventualSafeNodes(self, graph: List[List[int]]) -> List[int]:
        n = len(graph)
        reverse = [[] for _ in range(n)]
        outdeg = [0] * n

        for u in range(n):
            outdeg[u] = len(graph[u])
            for v in graph[u]:
                reverse[v].append(u)

        q = deque(i for i in range(n) if outdeg[i] == 0)
        safe = [False] * n

        while q:
            node = q.popleft()
            safe[node] = True
            for prev in reverse[node]:
                outdeg[prev] -= 1
                if outdeg[prev] == 0:
                    q.append(prev)

        return [i for i in range(n) if safe[i]]
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
