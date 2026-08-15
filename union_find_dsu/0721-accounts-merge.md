---
title: "721. Accounts Merge"
leetcode_id: 721
difficulty: Medium
pattern: "Union Find DSU"
tags:
  - leetcode/medium
  - pattern/union-find-dsu
  - google-interview
---

# 721. Accounts Merge

**Difficulty:** Medium  
**Pattern:** [[Union Find DSU]]  
**LeetCode:** https://leetcode.com/problems/accounts-merge/

## Core Idea

Use the **Union Find DSU** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Emails belonging to the same account/person should be unioned.
2. Map each email to its owner's name.
3. For every account, union the first email with all other emails.
4. Group emails by DSU root.
5. Return `[name] + sorted(emails)` for each group.

## Complexity

Time: O(E α(E) + E log E). Space: O(E).

## Final Python Code

```python
from typing import List
from collections import defaultdict

class Solution:
    def accountsMerge(self, accounts: List[List[str]]) -> List[List[str]]:
        parent = {}
        email_to_name = {}

        def find(x):
            parent.setdefault(x, x)
            if parent[x] != x:
                parent[x] = find(parent[x])
            return parent[x]

        def union(a, b):
            parent[find(b)] = find(a)

        for account in accounts:
            name = account[0]
            first = account[1]
            for email in account[1:]:
                email_to_name[email] = name
                union(first, email)

        groups = defaultdict(list)
        for email in email_to_name:
            groups[find(email)].append(email)

        return [[email_to_name[root]] + sorted(emails) for root, emails in groups.items()]
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
