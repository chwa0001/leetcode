# Spiral Matrix Solution

## Problem

Given an `m x n` matrix, return all elements of the matrix in **spiral order**.

Example:

```python
matrix = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
]
```

Output:

```python
[1, 2, 3, 6, 9, 8, 7, 4, 5]
```

---

## Core Idea

The cleanest way to solve Spiral Matrix is to use **four boundaries**:

```python
top
bottom
left
right
```

These boundaries represent the current layer of the matrix that has not been visited yet.

At each round, we traverse four directions:

1. Left → Right across the top row
2. Top → Bottom down the right column
3. Right → Left across the bottom row
4. Bottom → Top up the left column

After finishing each direction, we shrink the corresponding boundary.

---

## Boundary Meaning

For a matrix:

```python
matrix = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
]
```

Initial boundaries are:

```python
top = 0
bottom = 2
left = 0
right = 2
```

This means the current unvisited area is:

```text
row range:    top → bottom
column range: left → right
```

After completing the outer layer, the boundaries shrink inward.

---

## Step-by-Step Example

Input:

```python
matrix = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
]
```

### First round

Traverse top row:

```python
1, 2, 3
```

Then shrink top:

```python
top += 1
```

Traverse right column:

```python
6, 9
```

Then shrink right:

```python
right -= 1
```

Traverse bottom row from right to left:

```python
8, 7
```

Then shrink bottom:

```python
bottom -= 1
```

Traverse left column from bottom to top:

```python
4
```

Then shrink left:

```python
left += 1
```

Now the remaining inner matrix is only:

```python
5
```

Final result:

```python
[1, 2, 3, 6, 9, 8, 7, 4, 5]
```

---

## Correct Python Solution

```python
from typing import List

class Solution:
    def spiralOrder(self, matrix: List[List[int]]) -> List[int]:
        if not matrix or not matrix[0]:
            return []

        res = []

        top = 0
        bottom = len(matrix) - 1
        left = 0
        right = len(matrix[0]) - 1

        while top <= bottom and left <= right:
            # 1. Move left to right on the top row
            for col in range(left, right + 1):
                res.append(matrix[top][col])
            top += 1

            # 2. Move top to bottom on the right column
            for row in range(top, bottom + 1):
                res.append(matrix[row][right])
            right -= 1

            # 3. Move right to left on the bottom row
            if top <= bottom:
                for col in range(right, left - 1, -1):
                    res.append(matrix[bottom][col])
                bottom -= 1

            # 4. Move bottom to top on the left column
            if left <= right:
                for row in range(bottom, top - 1, -1):
                    res.append(matrix[row][left])
                left += 1

        return res
```

---

## Why We Need These Two Checks

These two conditions are important:

```python
if top <= bottom:
```

and:

```python
if left <= right:
```

They prevent duplicate traversal when the matrix has only one row or one column remaining.

Example:

```python
matrix = [[1, 2, 3]]
```

After traversing left to right, `top` becomes larger than `bottom`, so we should not traverse the bottom row again.

Example:

```python
matrix = [
    [1],
    [2],
    [3]
]
```

After traversing top to bottom, `right` becomes smaller than `left`, so we should not traverse the left column again.

---

## Common Mistakes

### Mistake 1: Using only `i`, `j`, and direction logic

Some solutions try to move cell by cell using position variables:

```python
i, j
```

This can work, but it often becomes complicated because you need to track:

- current direction
- visited cells
- boundary changes
- corner turns
- duplicate prevention

Using four boundaries is simpler and less error-prone.

---

### Mistake 2: Updating boundaries at the wrong time

Boundary updates must happen **after completing one direction**.

For example, after traversing the top row:

```python
for col in range(left, right + 1):
    res.append(matrix[top][col])
top += 1
```

Do not update `top` before finishing the row.

---

### Mistake 3: Forgetting single-row or single-column cases

Without boundary checks, this input may produce duplicates:

```python
[[1, 2, 3]]
```

Expected:

```python
[1, 2, 3]
```

Wrong outputs may include duplicated elements if bottom traversal is still executed.

---

## Complexity

Let:

```python
m = number of rows
n = number of columns
```

Every element is visited exactly once.

Time complexity:

```text
O(m * n)
```

Space complexity:

```text
O(1)
```

excluding the output list.

If counting the output list, space complexity is:

```text
O(m * n)
```

---

## Interview Explanation

A good interview explanation:

> I use four boundaries: top, bottom, left, and right. Each loop processes one layer of the matrix. I first traverse the top row from left to right, then the right column from top to bottom, then the bottom row from right to left if it still exists, and finally the left column from bottom to top if it still exists. After each traversal, I shrink the corresponding boundary. This continues until the boundaries cross.

---

## Key Pattern to Remember

```python
while top <= bottom and left <= right:
    go right
    top += 1

    go down
    right -= 1

    if top <= bottom:
        go left
        bottom -= 1

    if left <= right:
        go up
        left += 1
```

This pattern is the core of Spiral Matrix.

---

## Related Problems

- [[LeetCode 54 - Spiral Matrix]]
- [[LeetCode 59 - Spiral Matrix II]]
- [[Matrix Traversal Patterns]]
- [[Two Pointers and Boundary Simulation]]

---

## Tags

#leetcode #matrix #simulation #two-pointers #boundary-traversal #python
