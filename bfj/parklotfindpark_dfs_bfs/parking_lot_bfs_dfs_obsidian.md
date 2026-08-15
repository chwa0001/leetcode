# Parking Lot Grid Problem: BFS / DFS

## Problem Setup

In a parking lot grid problem, you usually have a 2D grid such as:

```text
[
  ["S", ".", ".", "X"],
  ["X", ".", "P", "."],
  [".", ".", "X", "P"]
]
```

Common meanings:

| Symbol | Meaning |
|---|---|
| `S` | Start position / car position |
| `.` | Road / empty path |
| `P` | Parking space |
| `X` | Obstacle / blocked cell |

You can usually move in 4 directions:

```python
directions = [(1, 0), (-1, 0), (0, 1), (0, -1)]
```

---

## When to Use BFS vs DFS

| Question Type | Best Choice |
|---|---|
| Find shortest path | BFS |
| Find nearest parking space | BFS |
| Minimum number of steps | BFS |
| Check whether a parking space is reachable | DFS or BFS |
| Count reachable parking spaces | DFS or BFS |
| Count connected regions / islands | DFS or BFS |

The key rule:

> If the problem asks for the shortest path, nearest target, or minimum steps, use **BFS**.

DFS is useful when you only need to know whether something is reachable, or when you need to explore an entire connected component.

---

# BFS: Find the Nearest Parking Space

BFS stands for **Breadth-First Search**.

It explores the grid level by level:

```text
distance 0: start
distance 1: neighbors of start
distance 2: neighbors of neighbors
distance 3: ...
```

Because BFS explores all cells at distance `1` before distance `2`, and all cells at distance `2` before distance `3`, the first parking space found is guaranteed to be the nearest one.

---

## Python BFS Solution

```python
from collections import deque
from typing import List

def nearest_parking_lot(grid: List[List[str]]) -> int:
    rows, cols = len(grid), len(grid[0])

    # Step 1: Find start position
    start = None
    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == "S":
                start = (r, c)
                break
        if start:
            break

    if not start:
        return -1

    # Step 2: BFS
    queue = deque()
    queue.append((start[0], start[1], 0))  # row, col, distance

    visited = set()
    visited.add(start)

    directions = [(1, 0), (-1, 0), (0, 1), (0, -1)]

    while queue:
        r, c, dist = queue.popleft()

        # Found parking space
        if grid[r][c] == "P":
            return dist

        for dr, dc in directions:
            nr, nc = r + dr, c + dc

            if (
                0 <= nr < rows and
                0 <= nc < cols and
                grid[nr][nc] != "X" and
                (nr, nc) not in visited
            ):
                visited.add((nr, nc))
                queue.append((nr, nc, dist + 1))

    return -1
```

---

## Example

```python
grid = [
    ["S", ".", ".", "X"],
    ["X", ".", "P", "."],
    [".", ".", "X", "P"]
]

print(nearest_parking_lot(grid))
```

Output:

```python
3
```

One possible shortest path:

```text
S -> . -> . -> P
```

---

# DFS: Check Whether Any Parking Space Is Reachable

DFS stands for **Depth-First Search**.

DFS explores one path as deeply as possible before trying another path.

DFS can answer:

> Can I reach at least one parking space?

But DFS does **not** guarantee the shortest path.

---

## Python DFS Solution

```python
from typing import List

def can_reach_parking(grid: List[List[str]]) -> bool:
    rows, cols = len(grid), len(grid[0])

    start = None
    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == "S":
                start = (r, c)
                break
        if start:
            break

    if not start:
        return False

    visited = set()
    directions = [(1, 0), (-1, 0), (0, 1), (0, -1)]

    def dfs(r, c):
        if (
            r < 0 or r >= rows or
            c < 0 or c >= cols or
            grid[r][c] == "X" or
            (r, c) in visited
        ):
            return False

        if grid[r][c] == "P":
            return True

        visited.add((r, c))

        for dr, dc in directions:
            if dfs(r + dr, c + dc):
                return True

        return False

    return dfs(start[0], start[1])
```

---

# BFS Template to Memorize

```python
from collections import deque

queue = deque([(start_r, start_c, 0)])
visited = set([(start_r, start_c)])

while queue:
    r, c, dist = queue.popleft()

    if target_found:
        return dist

    for dr, dc in directions:
        nr, nc = r + dr, c + dc

        if valid_cell and (nr, nc) not in visited:
            visited.add((nr, nc))
            queue.append((nr, nc, dist + 1))
```

---

# DFS Template to Memorize

```python
def dfs(r, c):
    if out_of_bounds or blocked or visited:
        return

    visited.add((r, c))

    for dr, dc in directions:
        dfs(r + dr, c + dc)
```

---

# Interview Summary

For parking lot / maze / grid problems:

- Use **BFS** when the problem asks for the closest parking space or minimum number of steps.
- Use **DFS** when the problem asks whether a parking space is reachable.
- Always maintain a `visited` set to avoid infinite loops.
- Always check boundary conditions before visiting a cell.
- Obstacles like `X` should not be entered.
- BFS usually stores `(row, col, distance)`.
- DFS usually uses recursion or a stack.

---

# Time and Space Complexity

Let:

```text
m = number of rows
n = number of columns
```

Both BFS and DFS visit each cell at most once.

## Time Complexity

```text
O(m * n)
```

## Space Complexity

```text
O(m * n)
```

The space is used by:

- `visited` set
- BFS queue or DFS recursion stack

---

# Final Rule

> Parking lot + nearest space + minimum steps = **BFS**.

> Parking lot + reachability / connected area = **DFS or BFS**.
