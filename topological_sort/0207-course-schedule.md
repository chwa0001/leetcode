---
title: "207. Course Schedule"
leetcode_id: 207
difficulty: Medium
pattern: "Topological Sort"
tags:
  - leetcode/medium
  - pattern/topological-sort
  - google-interview
---

# 207. Course Schedule

**Difficulty:** Medium  
**Pattern:** [[Topological Sort]]  
**LeetCode:** https://leetcode.com/problems/course-schedule/

## Core Idea

Use the **Topological Sort** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Build a directed graph prerequisite -> course.
2. Compute indegree for every course.
3. Put all indegree-0 courses into a queue.
4. Pop courses and reduce indegree of dependent courses.
5. If you process all courses, no cycle exists.

## Complexity

Time: O(V + E). Space: O(V + E).

## Final Python Code

```python
from typing import List
from collections import deque, defaultdict

class Solution:
    def canFinish(self, numCourses: int, prerequisites: List[List[int]]) -> bool:
        graph = defaultdict(list)
        indeg = [0] * numCourses

        for course, pre in prerequisites:
            graph[pre].append(course)
            indeg[course] += 1

        q = deque(i for i in range(numCourses) if indeg[i] == 0)
        taken = 0

        while q:
            cur = q.popleft()
            taken += 1
            for nxt in graph[cur]:
                indeg[nxt] -= 1
                if indeg[nxt] == 0:
                    q.append(nxt)

        return taken == numCourses
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
