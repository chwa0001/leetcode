---
title: "LeetCode 113 - Path Sum II"
tags:
  - leetcode
  - binary-tree
  - dfs
  - backtracking
  - recursion
  - medium
patterns:
  - DFS
  - Backtracking
  - Root-to-leaf path
difficulty: Medium
---

# LeetCode 113 - Path Sum II

## Problem Summary

Given the root of a binary tree and an integer `targetSum`, return all root-to-leaf paths where the sum of the node values in the path equals `targetSum`.

A **leaf** is a node with no left or right child.

---

## Core Idea

This problem is a classic:

> **DFS + Backtracking + Root-to-leaf path**

At each node, we maintain:

- the current path from root to current node
- the remaining sum needed to reach `targetSum`
- the result list containing all valid paths

For every node:

1. Add the current node value to the path.
2. Check whether the current node is a leaf.
3. If it is a leaf and its value equals the remaining sum, save a copy of the path.
4. Otherwise, continue DFS on the left and right children.
5. Remove the current node from the path before returning to the parent.

The last step is called **backtracking**.

---

## Why Backtracking Is Needed

Suppose we have this tree:

```text
      5
     / \
    4   8
```

When DFS explores the left child:

```python
path = [5, 4]
```

After finishing node `4`, we must remove it before exploring node `8`.

So we do:

```python
path.pop()
```

Then the path becomes:

```python
path = [5]
```

Now DFS can correctly explore the right child:

```python
path = [5, 8]
```

Without `pop()`, the path would incorrectly become:

```python
[5, 4, 8]
```

That is not a valid root-to-leaf path.

---

## Important Line: Copy the Path

When we find a valid path, we write:

```python
res.append(path.copy())
```

or:

```python
pathsList.append(list(pathNodes))
```

This creates a **copy** of the current path.

This is important because `path` will continue changing during DFS.

If we wrote this instead:

```python
res.append(path)
```

Then every saved result would point to the same list object. Later `pop()` operations would modify the saved answer.

So always remember:

```python
res.append(path.copy())
```

---

## Clean Python Solution

```python
# Definition for a binary tree node.
# class TreeNode:
#     def __init__(self, val=0, left=None, right=None):
#         self.val = val
#         self.left = left
#         self.right = right

from typing import List, Optional

class Solution:
    def pathSum(self, root: Optional[TreeNode], targetSum: int) -> List[List[int]]:
        res = []
        path = []

        def dfs(node, remaining):
            if not node:
                return

            # choose current node
            path.append(node.val)

            # check leaf node
            if not node.left and not node.right:
                if node.val == remaining:
                    res.append(path.copy())
            else:
                # explore children
                dfs(node.left, remaining - node.val)
                dfs(node.right, remaining - node.val)

            # backtrack
            path.pop()

        dfs(root, targetSum)
        return res
```

---

## Original Style Solution

```python
class Solution:

    def recurseTree(
        self,
        node: TreeNode,
        remainingSum: int,
        pathNodes: List[int],
        pathsList: List[List[int]],
    ) -> None:

        if not node:
            return

        pathNodes.append(node.val)

        if remainingSum == node.val and not node.left and not node.right:
            pathsList.append(list(pathNodes))
        else:
            self.recurseTree(
                node.left,
                remainingSum - node.val,
                pathNodes,
                pathsList,
            )
            self.recurseTree(
                node.right,
                remainingSum - node.val,
                pathNodes,
                pathsList,
            )

        pathNodes.pop()

    def pathSum(self, root: TreeNode, targetSum: int) -> List[List[int]]:
        pathsList = []
        self.recurseTree(root, targetSum, [], pathsList)
        return pathsList
```

---

## Example

Input:

```text
root = [5,4,8,11,null,13,4,7,2,null,null,5,1]
targetSum = 22
```

Tree:

```text
        5
       / \
      4   8
     /   / \
    11  13  4
   /  \    / \
  7    2  5   1
```

Valid paths:

```text
5 -> 4 -> 11 -> 2 = 22
5 -> 8 -> 4 -> 5 = 22
```

Output:

```python
[[5, 4, 11, 2], [5, 8, 4, 5]]
```

---

## Dry Run

For the path:

```text
5 -> 4 -> 11 -> 2
```

Initial target:

```text
targetSum = 22
```

Step by step:

```text
Visit 5
remaining = 22 - 5 = 17
path = [5]

Visit 4
remaining = 17 - 4 = 13
path = [5, 4]

Visit 11
remaining = 13 - 11 = 2
path = [5, 4, 11]

Visit 2
remaining = 2
path = [5, 4, 11, 2]
```

Node `2` is a leaf and:

```text
node.val == remaining
2 == 2
```

So we save:

```python
[5, 4, 11, 2]
```

Then backtrack:

```text
pop 2
pop 11
pop 4
```

DFS continues searching other branches.

---

## Backtracking Template for Tree Path Problems

```python
def dfs(node):
    if not node:
        return

    path.append(node.val)

    if leaf_condition:
        res.append(path.copy())
    else:
        dfs(node.left)
        dfs(node.right)

    path.pop()
```

The three most important lines are:

```python
path.append(node.val)
res.append(path.copy())
path.pop()
```

---

## Complexity Analysis

Let:

- `n` be the number of nodes in the tree
- `h` be the height of the tree
- `k` be the number of valid paths

### Time Complexity

Basic DFS visits every node once:

```text
O(n)
```

However, each time we find a valid path, we copy the current path:

```python
res.append(path.copy())
```

Copying one path costs up to `O(h)`.

So the more precise complexity is:

```text
O(n + k * h)
```

In most interviews, saying `O(n)` for traversal is acceptable, but mention the path-copying cost if asked deeply.

### Space Complexity

The recursion stack and path list store one root-to-current-node path.

```text
O(h)
```

Worst case skewed tree:

```text
O(n)
```

Balanced tree:

```text
O(log n)
```

The output list is not usually counted as auxiliary space.

---

## Common Mistakes

### 1. Forgetting to pop

Wrong:

```python
path.append(node.val)
dfs(node.left)
dfs(node.right)
```

Correct:

```python
path.append(node.val)
dfs(node.left)
dfs(node.right)
path.pop()
```

---

### 2. Saving `path` directly

Wrong:

```python
res.append(path)
```

Correct:

```python
res.append(path.copy())
```

---

### 3. Not checking leaf node

Wrong:

```python
if remaining == node.val:
    res.append(path.copy())
```

This is wrong because the path must end at a leaf.

Correct:

```python
if not node.left and not node.right and remaining == node.val:
    res.append(path.copy())
```

---

## Interview Explanation

A good interview explanation:

> I use DFS to explore every root-to-leaf path. During traversal, I maintain a current path list and the remaining target sum. When I reach a leaf node, I check whether the leaf value equals the remaining sum. If yes, I append a copy of the current path to the result. After processing each node, I pop it from the path to backtrack, so sibling branches do not reuse the previous branch's nodes.

---

## Pattern Recognition

Use this pattern when the problem asks for:

- all root-to-leaf paths
- path sum in a binary tree
- collect all valid paths
- DFS where each branch needs its own state
- recursion with undo operation

Related problems:

- LeetCode 112 - Path Sum
- LeetCode 113 - Path Sum II
- LeetCode 257 - Binary Tree Paths
- LeetCode 437 - Path Sum III
- LeetCode 129 - Sum Root to Leaf Numbers

---

## Key Takeaway

For tree path problems, remember this structure:

```python
path.append(...)
dfs(...)
path.pop()
```

And when saving a result:

```python
res.append(path.copy())
```

This is the essence of DFS backtracking.
