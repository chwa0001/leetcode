---
title: "211. Design Add and Search Words Data Structure"
leetcode_id: 211
difficulty: Medium
pattern: "Trie"
tags:
  - leetcode/medium
  - pattern/trie
  - google-interview
---

# 211. Design Add and Search Words Data Structure

**Difficulty:** Medium  
**Pattern:** [[Trie]]  
**LeetCode:** https://leetcode.com/problems/design-add-and-search-words-data-structure/

## Core Idea

Use the **Trie** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Use Trie for adding words.
2. For search, `.` can match any child.
3. Run DFS over the pattern index and current node.
4. If character is normal, follow that child only.
5. If character is `.`, try all children.

## Complexity

addWord: O(L). search: O(26^dots * L) worst case. Space: O(total characters).

## Final Python Code

```python
class TrieNode:
    def __init__(self):
        self.children = {}
        self.is_word = False

class WordDictionary:
    def __init__(self):
        self.root = TrieNode()

    def addWord(self, word: str) -> None:
        node = self.root
        for ch in word:
            node = node.children.setdefault(ch, TrieNode())
        node.is_word = True

    def search(self, word: str) -> bool:
        def dfs(i, node):
            if i == len(word):
                return node.is_word

            ch = word[i]
            if ch == ".":
                return any(dfs(i + 1, child) for child in node.children.values())

            if ch not in node.children:
                return False
            return dfs(i + 1, node.children[ch])

        return dfs(0, self.root)
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
