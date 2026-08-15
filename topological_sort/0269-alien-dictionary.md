---
title: "269. Alien Dictionary"
leetcode_id: 269
difficulty: Hard
pattern: "Topological Sort"
tags:
  - leetcode/hard
  - pattern/topological-sort
  - google-interview
---

# 269. Alien Dictionary

**Difficulty:** Hard  
**Pattern:** [[Topological Sort]]  
**LeetCode:** https://leetcode.com/problems/alien-dictionary/

## Core Idea

Use the **Topological Sort** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Build ordering constraints by comparing adjacent words.
2. The first differing character gives an edge `a -> b`.
3. If a longer word appears before its own prefix, ordering is invalid.
4. Topologically sort all unique characters.
5. If the topo order does not include all characters, there is a cycle.

## Complexity

Time: O(total characters + edges). Space: O(unique characters + edges).

## Final Python Code

```python
from typing import List
from collections import defaultdict, deque

class Solution:
    def alienOrder(self, words: List[str]) -> str:
        graph = {ch: set() for word in words for ch in word}
        indeg = {ch: 0 for ch in graph}

        for w1, w2 in zip(words, words[1:]):
            if len(w1) > len(w2) and w1.startswith(w2):
                return ""
            for a, b in zip(w1, w2):
                if a != b:
                    if b not in graph[a]:
                        graph[a].add(b)
                        indeg[b] += 1
                    break

        q = deque(ch for ch in indeg if indeg[ch] == 0)
        order = []

        while q:
            ch = q.popleft()
            order.append(ch)
            for nxt in graph[ch]:
                indeg[nxt] -= 1
                if indeg[nxt] == 0:
                    q.append(nxt)

        return "".join(order) if len(order) == len(indeg) else ""
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
