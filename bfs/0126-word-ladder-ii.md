---
title: "126. Word Ladder II"
leetcode_id: 126
difficulty: Hard
pattern: "BFS"
tags:
  - leetcode/hard
  - pattern/bfs
  - google-interview
---

# 126. Word Ladder II

**Difficulty:** Hard  
**Pattern:** [[BFS]]  
**LeetCode:** https://leetcode.com/problems/word-ladder-ii/

## Core Idea

Use the **BFS** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Use BFS to build shortest-path parent relationships.
2. At each BFS level, expand current frontier words.
3. Generate neighbors by changing one character.
4. Only record parents for words first reached at the next shortest level.
5. Stop BFS after reaching `endWord` level.
6. Backtrack from `endWord` to `beginWord` using parents.

## Complexity

Time: O(n * L * 26 + output size). Space: O(n * L + output size).

## Final Python Code

```python
from typing import List
from collections import defaultdict, deque

class Solution:
    def findLadders(self, beginWord: str, endWord: str, wordList: List[str]) -> List[List[str]]:
        word_set = set(wordList)
        if endWord not in word_set:
            return []

        parents = defaultdict(list)
        level = {beginWord}
        found = False

        while level and not found:
            next_level = set()
            word_set -= level

            for word in level:
                for i in range(len(word)):
                    for ch in "abcdefghijklmnopqrstuvwxyz":
                        nxt = word[:i] + ch + word[i+1:]
                        if nxt in word_set:
                            if nxt == endWord:
                                found = True
                            next_level.add(nxt)
                            parents[nxt].append(word)
            level = next_level

        res = []
        path = [endWord]

        def backtrack(word):
            if word == beginWord:
                res.append(path[::-1])
                return
            for p in parents[word]:
                path.append(p)
                backtrack(p)
                path.pop()

        if found:
            backtrack(endWord)
        return res
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
