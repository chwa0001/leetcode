---
title: "212. Word Search II"
leetcode_id: 212
difficulty: Hard
pattern: "Trie"
tags:
  - leetcode/hard
  - pattern/trie
  - google-interview
---

# 212. Word Search II

**Difficulty:** Hard  
**Pattern:** [[Trie]]  
**LeetCode:** https://leetcode.com/problems/word-search-ii/

## Core Idea

Use the **Trie** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Build a Trie of all target words.
2. Run DFS from every board cell.
3. During DFS, follow Trie edges; stop early if character not present.
4. When a Trie node has a word, add it to results and clear it to avoid duplicates.
5. Mark board cell as visited temporarily.
6. Optional pruning: remove leaf nodes after exploration.

## Complexity

Time: O(mn * 4 * 3^(L-1)) worst case, heavily pruned by Trie. Space: O(total word chars).

## Final Python Code

```python
from typing import List

class TrieNode:
    def __init__(self):
        self.children = {}
        self.word = None

class Solution:
    def findWords(self, board: List[List[str]], words: List[str]) -> List[str]:
        root = TrieNode()
        for word in words:
            node = root
            for ch in word:
                node = node.children.setdefault(ch, TrieNode())
            node.word = word

        rows, cols = len(board), len(board[0])
        res = []

        def dfs(r, c, node):
            ch = board[r][c]
            if ch not in node.children:
                return

            nxt = node.children[ch]
            if nxt.word:
                res.append(nxt.word)
                nxt.word = None

            board[r][c] = "#"
            for dr, dc in [(1,0), (-1,0), (0,1), (0,-1)]:
                nr, nc = r + dr, c + dc
                if 0 <= nr < rows and 0 <= nc < cols and board[nr][nc] != "#":
                    dfs(nr, nc, nxt)
            board[r][c] = ch

        for r in range(rows):
            for c in range(cols):
                dfs(r, c, root)

        return res
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
