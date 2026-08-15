---
title: "133. Clone Graph"
leetcode_id: 133
difficulty: Medium
pattern: "Graph DFS BFS"
tags:
  - leetcode/medium
  - pattern/graph-dfs-bfs
  - google-interview
---

# 133. Clone Graph

**Difficulty:** Medium  
**Pattern:** [[Graph DFS BFS]]  
**LeetCode:** https://leetcode.com/problems/clone-graph/

## Core Idea

Use the **Graph DFS BFS** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Use DFS or BFS with a map from original node to cloned node.
2. If a node is already cloned, return the clone.
3. For each neighbor, recursively clone it and append to cloned neighbors.
4. The hashmap prevents cycles from causing infinite recursion.

## Complexity

Time: O(V + E). Space: O(V).

## Final Python Code

```python
class Solution:
    def cloneGraph(self, node: 'Node') -> 'Node':
        if not node:
            return None

        cloned = {}

        def dfs(cur):
            if cur in cloned:
                return cloned[cur]

            copy = Node(cur.val)
            cloned[cur] = copy
            for nei in cur.neighbors:
                copy.neighbors.append(dfs(nei))
            return copy

        return dfs(node)
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
