# DFS and BFS

## Core Idea

DFS and BFS are two common ways to **traverse/search a graph or tree**.

They answer this question:

> From this starting point, how do I visit all reachable nodes?

---

# 1. DFS — Depth-First Search

DFS means:

> Go as deep as possible first, then backtrack.

Think of exploring a maze:

```text
Start
  |
  A
 / \
B   C
|
D
```

DFS may visit:

```text
Start -> A -> B -> D -> C
```

It follows one path until it cannot go further, then comes back.

---

## DFS Using Recursion

```python
def dfs(node):
    if node is None:
        return

    print(node.val)

    dfs(node.left)
    dfs(node.right)
```

For a binary tree, this means:

```text
visit current node
then go left deeply
then go right deeply
```

---

## DFS for Grid Problems

Example: number of islands.

```python
def dfs(r, c):
    if r < 0 or r >= rows or c < 0 or c >= cols:
        return

    if grid[r][c] != "1":
        return

    grid[r][c] = "0"  # mark as visited

    dfs(r + 1, c)
    dfs(r - 1, c)
    dfs(r, c + 1)
    dfs(r, c - 1)
```

Meaning:

```text
If current cell is invalid, stop.
If current cell is not land, stop.
Otherwise mark it visited.
Then explore down, up, right, left.
```

This is DFS because each recursive call keeps going deeper into one direction before coming back.

---

# 2. BFS — Breadth-First Search

BFS means:

> Visit all nearby nodes first, then move farther away level by level.

Using the same tree:

```text
Start
  |
  A
 / \
B   C
|
D
```

BFS may visit:

```text
Start -> A -> B -> C -> D
```

It explores by distance from the start.

---

## BFS Using Queue

BFS usually uses a `queue`.

```python
from collections import deque

def bfs(root):
    if not root:
        return

    queue = deque([root])

    while queue:
        node = queue.popleft()
        print(node.val)

        if node.left:
            queue.append(node.left)

        if node.right:
            queue.append(node.right)
```

Important part:

```python
queue.popleft()
```

This means the node that entered first gets processed first.

That is why BFS visits level by level.

---

# DFS vs BFS

| Feature | DFS | BFS |
|---|---|---|
| Meaning | Go deep first | Go level by level |
| Data structure | Stack / recursion | Queue |
| Common use | Backtracking, path search, tree recursion | Shortest path in unweighted graph |
| Memory | Usually less for deep narrow graphs | Can be large for wide graphs |
| Typical Python tool | Recursion / list stack | `collections.deque` |

---

# Simple Graph Example

Graph:

```text
A -- B -- D
|
C
```

Adjacency list:

```python
graph = {
    "A": ["B", "C"],
    "B": ["A", "D"],
    "C": ["A"],
    "D": ["B"]
}
```

---

## DFS Version

```python
def dfs(graph, start):
    visited = set()

    def helper(node):
        if node in visited:
            return

        visited.add(node)
        print(node)

        for neighbor in graph[node]:
            helper(neighbor)

    helper(start)
```

Possible output:

```text
A
B
D
C
```

DFS goes deep through `B -> D` before coming back to `C`.

---

## BFS Version

```python
from collections import deque

def bfs(graph, start):
    visited = set([start])
    queue = deque([start])

    while queue:
        node = queue.popleft()
        print(node)

        for neighbor in graph[node]:
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append(neighbor)
```

Possible output:

```text
A
B
C
D
```

BFS visits neighbors of `A` first: `B` and `C`, then goes to `D`.

---

# Key Difference

DFS:

```text
I will finish this path first.
```

BFS:

```text
I will finish this level first.
```

---

# When to Use DFS in LeetCode

Use **DFS** when you see:

```text
all paths
backtracking
tree recursion
island / connected component
```

Common DFS problems:

- Number of Islands
- Path Sum
- Subsets
- Permutations
- Combination Sum
- Clone Graph

---

# When to Use BFS in LeetCode

Use **BFS** when you see:

```text
shortest path
minimum steps
level order traversal
nearest target
```

Common BFS problems:

- Binary Tree Level Order Traversal
- Rotting Oranges
- Word Ladder
- Shortest Path in Binary Matrix
- Walls and Gates

---

# Time and Space Complexity

For both DFS and BFS on a graph:

```text
V = number of vertices / nodes
E = number of edges
```

Time complexity:

```text
O(V + E)
```

Because each node and edge is processed at most once.

Space complexity:

```text
O(V)
```

Because we may store visited nodes, recursion stack, stack, or queue.

---

# Quick Memory Trick

```text
DFS = Deep First
BFS = Broad First
```

DFS goes down one branch deeply.

BFS spreads out level by level.
