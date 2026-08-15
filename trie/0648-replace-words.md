---
title: "648. Replace Words"
leetcode_id: 648
difficulty: Medium
pattern: "Trie"
tags:
  - leetcode/medium
  - pattern/trie
  - google-interview
---

# 648. Replace Words

**Difficulty:** Medium  
**Pattern:** [[Trie]]  
**LeetCode:** https://leetcode.com/problems/replace-words/

## Core Idea

Use the **Trie** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Build a Trie from dictionary roots.
2. For each sentence word, walk the Trie character by character.
3. The first node marked as a word is the shortest replacement root.
4. If traversal fails before finding a root, keep original word.

## Complexity

Time: O(total dictionary chars + total sentence chars). Space: O(total dictionary chars).

## Final Python Code

```python
from typing import List

class TrieNode:
    def __init__(self):
        self.children = {}
        self.word = None

class Solution:
    def replaceWords(self, dictionary: List[str], sentence: str) -> str:
        root = TrieNode()

        for w in dictionary:
            node = root
            for ch in w:
                node = node.children.setdefault(ch, TrieNode())
            node.word = w

        def replace(word):
            node = root
            for ch in word:
                if ch not in node.children:
                    return word
                node = node.children[ch]
                if node.word:
                    return node.word
            return word

        return " ".join(replace(w) for w in sentence.split())
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
