---
title: "208. Implement Trie Prefix Tree"
leetcode_id: 208
difficulty: Medium
pattern: "Trie"
tags:
  - leetcode/medium
  - pattern/trie
  - google-interview
---

# 208. Implement Trie Prefix Tree

**Difficulty:** Medium  
**Pattern:** [[Trie]]  
**LeetCode:** https://leetcode.com/problems/implement-trie-prefix-tree/

## Core Idea

Use the **Trie** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Each Trie node stores children and an `is_word` flag.
2. Insert walks/creates nodes for each character.
3. Search walks all characters and then checks `is_word`.
4. StartsWith walks prefix characters and returns true if traversal succeeds.

## Complexity

insert/search/startsWith: O(L). Space: O(total inserted characters).

## Final Python Code

```python
class TrieNode:
    def __init__(self):
        self.children = {}
        self.is_word = False

class Trie:
    def __init__(self):
        self.root = TrieNode()

    def insert(self, word: str) -> None:
        node = self.root
        for ch in word:
            node = node.children.setdefault(ch, TrieNode())
        node.is_word = True

    def search(self, word: str) -> bool:
        node = self.root
        for ch in word:
            if ch not in node.children:
                return False
            node = node.children[ch]
        return node.is_word

    def startsWith(self, prefix: str) -> bool:
        node = self.root
        for ch in prefix:
            if ch not in node.children:
                return False
            node = node.children[ch]
        return True
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
