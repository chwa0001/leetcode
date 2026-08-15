---
title: "210. Course Schedule II"
leetcode_id: 210
difficulty: Medium
pattern: "Topological Sort"
tags:
  - leetcode/medium
  - pattern/topological-sort
  - google-interview
---

# 210. Course Schedule II

**Difficulty:** Medium  
**Pattern:** [[Topological Sort]]  
**LeetCode:** https://leetcode.com/problems/course-schedule-ii/

## Core Idea

Use the **Topological Sort** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Same as Course Schedule, but record the BFS order.
2. Build graph and indegrees.
3. Start with all zero-indegree courses.
4. Append each popped course to result.
5. Return result only if it contains all courses; otherwise return empty list.

## Complexity

Time: O(V + E). Space: O(V + E).

## Final Python Code

```python
from typing import List
from collections import deque, defaultdict

class Solution:
    def findOrder(self, numCourses: int, prerequisites: List[List[int]]) -> List[int]:
        graph = defaultdict(list)
        indeg = [0] * numCourses

        for course, pre in prerequisites:
            graph[pre].append(course)
            indeg[course] += 1

        q = deque(i for i in range(numCourses) if indeg[i] == 0)
        order = []

        while q:
            cur = q.popleft()
            order.append(cur)
            for nxt in graph[cur]:
                indeg[nxt] -= 1
                if indeg[nxt] == 0:
                    q.append(nxt)

        return order if len(order) == numCourses else []
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
