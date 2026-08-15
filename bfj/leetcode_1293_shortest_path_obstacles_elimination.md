# LeetCode 1293 - Shortest Path in a Grid with Obstacles Elimination

## Problem

Given a grid with obstacles, find the shortest path from the top-left corner to the bottom-right corner.

You may move in four directions:

- Up
- Down
- Left
- Right

Each cell is either:

```text
0 = empty cell
1 = obstacle
```

You are allowed to remove at most `k` obstacles.

Return the minimum number of steps needed to reach the bottom-right cell. If it is impossible, return `-1`.

LeetCode problem: **1293. Shortest Path in a Grid with Obstacles Elimination**

---

## Important Clarification

The problem is not asking for the number of unique paths.

It asks for the **shortest path length**.

So this is not a normal dynamic programming path-counting problem.

This is a **shortest path problem**, so the correct pattern is:

```text
BFS on grid with extra state
```

---

## Pattern

### Pattern Name

```text
Shortest Path in Grid with Extra State
```

Normal BFS state in a grid is:

```python
(row, col)
```

But in this problem, reaching the same cell with different remaining obstacle removals is not the same.

For example:

```python
(2, 3, 0)  # reached cell (2, 3), but no obstacle removals left
(2, 3, 2)  # reached cell (2, 3), still can remove 2 obstacles
```

The second state is better because it has more future options.

So the real BFS state should be:

```python
(row, col, remaining_k)
```

---

## Why BFS?

This is a shortest path problem on an unweighted grid.

Every move has equal cost:

```text
1 step
```

Whenever each edge or move has the same cost, BFS is the correct algorithm for shortest path.

DFS is not suitable because DFS may explore a long path before a short one.

Dynamic programming is also not natural here because movement is allowed in four directions, which creates cycles.

---

## Step-by-Step Guidance

### Step 1: Start from the top-left cell

Initial state:

```python
(0, 0, k, 0)
```

Meaning:

```text
row = 0
col = 0
remaining_k = k
steps = 0
```

---

### Step 2: Use a queue for BFS

BFS uses a queue because we want to process states level by level.

```python
queue = deque()
queue.append((0, 0, k, 0))
```

---

### Step 3: Try four directions

From each cell, try moving:

```python
directions = [
    (1, 0),   # down
    (-1, 0),  # up
    (0, 1),   # right
    (0, -1)   # left
]
```

---

### Step 4: Handle empty cells and obstacles

For the next cell:

```python
new_remaining_k = remaining_k - grid[nr][nc]
```

If the next cell is empty:

```python
grid[nr][nc] == 0
```

Then:

```python
new_remaining_k = remaining_k
```

If the next cell is an obstacle:

```python
grid[nr][nc] == 1
```

Then:

```python
new_remaining_k = remaining_k - 1
```

If `new_remaining_k < 0`, it means we do not have enough obstacle removals left, so this move is invalid.

---

### Step 5: Use visited with full state

This is the most important part.

Wrong:

```python
visited.add((row, col))
```

Correct:

```python
visited.add((row, col, remaining_k))
```

Because reaching the same cell with different remaining obstacle removals creates different future possibilities.

---

### Step 6: Return when reaching the target

The first time BFS reaches:

```python
(rows - 1, cols - 1)
```

Return:

```python
steps + 1
```

Because BFS guarantees this is the shortest path.

---

## Python Solution

```python
from collections import deque
from typing import List

class Solution:
    def shortestPath(self, grid: List[List[int]], k: int) -> int:
        rows = len(grid)
        cols = len(grid[0])

        # If start is already the destination
        if rows == 1 and cols == 1:
            return 0

        # Optimization:
        # The shortest possible path without detour is:
        # (rows - 1) down moves + (cols - 1) right moves
        # = rows + cols - 2
        #
        # If k is large enough to remove all obstacles on a direct path,
        # we can immediately return the Manhattan distance.
        if k >= rows + cols - 3:
            return rows + cols - 2

        queue = deque()
        queue.append((0, 0, k, 0))  # row, col, remaining_k, steps

        visited = set()
        visited.add((0, 0, k))

        directions = [
            (1, 0),   # down
            (-1, 0),  # up
            (0, 1),   # right
            (0, -1)   # left
        ]

        while queue:
            row, col, remaining_k, steps = queue.popleft()

            for dr, dc in directions:
                nr = row + dr
                nc = col + dc

                # Check boundary
                if nr < 0 or nr >= rows or nc < 0 or nc >= cols:
                    continue

                # If grid[nr][nc] is 1, we spend one obstacle removal.
                # If grid[nr][nc] is 0, remaining_k does not change.
                new_remaining_k = remaining_k - grid[nr][nc]

                # Cannot move if we need to remove an obstacle but have no removals left
                if new_remaining_k < 0:
                    continue

                # If target is reached, return shortest steps
                if nr == rows - 1 and nc == cols - 1:
                    return steps + 1

                new_state = (nr, nc, new_remaining_k)

                if new_state not in visited:
                    visited.add(new_state)
                    queue.append((nr, nc, new_remaining_k, steps + 1))

        return -1
```

---

## Complexity Analysis

Let:

```text
m = number of rows
n = number of columns
k = obstacle eliminations allowed
```

Each cell can be visited with different remaining `k` values.

Number of possible states:

```text
m * n * (k + 1)
```

### Time Complexity

```text
O(m * n * k)
```

### Space Complexity

```text
O(m * n * k)
```

The space is used by:

- BFS queue
- visited set

---

## Why the Optimization Works

The shortest possible path from top-left to bottom-right, ignoring obstacles, is the Manhattan distance:

```python
(rows - 1) + (cols - 1)
```

Which equals:

```python
rows + cols - 2
```

Along such a direct path, there are at most:

```python
rows + cols - 3
```

cells that could be obstacles, excluding the starting cell.

Since LeetCode guarantees the start and end cells are empty, if:

```python
k >= rows + cols - 3
```

Then we can remove all obstacles on a shortest direct path.

So we can immediately return:

```python
rows + cols - 2
```

---

## Common Mistake

### Mistake

Using only `(row, col)` in visited:

```python
visited.add((row, col))
```

This is wrong because it may wrongly block a better path.

Example:

```python
(2, 3, 0)
(2, 3, 2)
```

Both are at the same cell, but the second state is better because it still has 2 obstacle removals left.

### Correct Version

```python
visited.add((row, col, remaining_k))
```

---

## Interview Explanation

You can explain it like this:

> This is a shortest path problem on an unweighted grid, so I use BFS. However, the state cannot be only the cell position because the number of remaining obstacle eliminations changes the future possibilities. Therefore, I define each BFS state as `(row, col, remaining_k)`. When moving into an obstacle cell, I reduce `remaining_k` by one. I store visited states as `(row, col, remaining_k)` to avoid revisiting identical states. Since BFS explores by increasing path length, the first time I reach the bottom-right cell is the shortest path.

---

## Mental Template

When you see:

```text
Shortest path in grid + limited resource
```

Think:

```python
BFS state = position + resource
```

Examples:

| Problem Type | State |
|---|---|
| Grid with obstacle removals | `(row, col, remaining_k)` |
| Grid with keys | `(row, col, key_mask)` |
| Grid with health | `(row, col, health)` |
| Grid with fuel | `(row, col, fuel)` |

---

## Final Key Takeaway

The core idea is:

```python
(row, col) is not enough
```

You must include the remaining obstacle eliminations:

```python
(row, col, remaining_k)
```

That is the main pattern behind LeetCode 1293.
