# Maximum Sum Submatrix

## Problem Meaning

The **submatrix with the largest sum** means:

Given a 2D matrix of numbers, find a **rectangular area** inside the matrix whose elements add up to the maximum possible value.

A **submatrix** must use:

- Continuous rows
- Continuous columns
- A rectangular shape

---

## Example

```python
matrix = [
    [ 1, -2,  3],
    [-4,  5,  6],
    [ 7, -8,  9]
]
```

One possible submatrix is:

```python
[
    [5, 6],
    [-8, 9]
]
```

Its sum is:

```text
5 + 6 - 8 + 9 = 12
```

But the largest-sum submatrix is:

```python
[
    [3],
    [6],
    [9]
]
```

Its sum is:

```text
3 + 6 + 9 = 18
```

So the answer is:

```text
18
```

---

## Key Idea

This problem is the **2D version of Maximum Subarray Sum**.

The 1D version uses **Kadane's Algorithm**.

Example:

```python
nums = [-2, 1, -3, 4, -1, 2, 1, -5, 4]
```

The maximum subarray is:

```python
[4, -1, 2, 1]
```

Sum:

```text
4 + (-1) + 2 + 1 = 6
```

For the 2D matrix problem, we reduce the matrix into many 1D maximum subarray problems.

---

## Core Strategy

Fix two row boundaries:

```text
top row
bottom row
```

Then compress all values between these two rows into a 1D array.

Each element in the compressed array represents the sum of one column between `top` and `bottom`.

After that, apply **Kadane's Algorithm** to find the best continuous columns.

---

## Visual Example

Given:

```python
matrix = [
    [ 1, -2,  3],
    [-4,  5,  6],
    [ 7, -8,  9]
]
```

Suppose:

```text
top = 0
bottom = 2
```

Then we compress each column:

```text
column 0: 1 + (-4) + 7 = 4
column 1: -2 + 5 + (-8) = -5
column 2: 3 + 6 + 9 = 18
```

Compressed array:

```python
[4, -5, 18]
```

Now the problem becomes:

> Find the maximum subarray sum of `[4, -5, 18]`.

The best subarray is:

```python
[18]
```

So for this row range, the best submatrix sum is:

```text
18
```

---

## Python Solution

```python
from typing import List

class Solution:
    def maxSumSubmatrix(self, matrix: List[List[int]]) -> int:
        rows = len(matrix)
        cols = len(matrix[0])

        max_sum = float("-inf")

        for top in range(rows):
            col_sums = [0] * cols

            for bottom in range(top, rows):
                for c in range(cols):
                    col_sums[c] += matrix[bottom][c]

                # Kadane's Algorithm on compressed column sums
                current_sum = 0

                for num in col_sums:
                    current_sum = max(num, current_sum + num)
                    max_sum = max(max_sum, current_sum)

        return max_sum
```

---

## Step-by-Step Explanation

### Step 1: Get matrix size

```python
rows = len(matrix)
cols = len(matrix[0])
```

We need the number of rows and columns.

---

### Step 2: Initialize answer

```python
max_sum = float("-inf")
```

We use negative infinity because the matrix may contain all negative numbers.

Example:

```python
[
    [-5, -2],
    [-3, -9]
]
```

The answer should be:

```text
-2
```

not `0`.

---

### Step 3: Fix the top row

```python
for top in range(rows):
```

We try every possible top boundary.

---

### Step 4: Initialize compressed column sums

```python
col_sums = [0] * cols
```

This array stores the sum of each column between the current `top` and `bottom` rows.

---

### Step 5: Expand the bottom row

```python
for bottom in range(top, rows):
```

For each `top`, we try every possible `bottom`.

---

### Step 6: Update column sums

```python
for c in range(cols):
    col_sums[c] += matrix[bottom][c]
```

This compresses the rows from `top` to `bottom` into a single array.

---

### Step 7: Run Kadane's Algorithm

```python
current_sum = 0

for num in col_sums:
    current_sum = max(num, current_sum + num)
    max_sum = max(max_sum, current_sum)
```

This finds the maximum continuous column range for the current row range.

---

## Why Kadane Works Here

For a fixed pair of rows, the height of the submatrix is fixed.

Now we only need to choose the best left and right column boundaries.

That becomes a 1D maximum subarray problem.

So:

```text
2D submatrix problem
= fixed top/bottom rows
+ 1D maximum subarray over columns
```

---

## Complexity

Let:

```text
m = number of rows
n = number of columns
```

### Time Complexity

```text
O(m² * n)
```

Because:

- We choose two row boundaries: `O(m²)`
- For each pair of rows, we scan columns once: `O(n)`

### Space Complexity

```text
O(n)
```

Because we only store one compressed column-sum array.

---

## Important Edge Cases

### Case 1: All negative numbers

```python
matrix = [
    [-5, -2],
    [-3, -9]
]
```

Answer:

```text
-2
```

The largest submatrix is just:

```python
[[-2]]
```

---

### Case 2: Single row

```python
matrix = [[1, -2, 3, 4]]
```

This becomes a normal 1D maximum subarray problem.

Answer:

```text
7
```

Because:

```python
[3, 4]
```

---

### Case 3: Single column

```python
matrix = [
    [1],
    [-2],
    [3],
    [4]
]
```

Answer:

```text
7
```

Because:

```python
[
    [3],
    [4]
]
```

---

## Interview Summary

Use this explanation in an interview:

> The largest sum submatrix is the rectangular region with the maximum total sum. I can solve it by fixing the top and bottom rows, compressing the values between them into a 1D column-sum array, and then applying Kadane's Algorithm to find the best left and right column boundaries. This reduces the 2D problem into multiple 1D maximum subarray problems.

---

## Template to Remember

```python
for top in range(rows):
    col_sums = [0] * cols

    for bottom in range(top, rows):
        for c in range(cols):
            col_sums[c] += matrix[bottom][c]

        # run Kadane on col_sums
```

---

## Related Problems

- Maximum Subarray
- Maximum Product Subarray
- Maximum Sum Rectangle in a 2D Matrix
- Submatrix Sum Equals K
- Maximum Sum of Rectangle No Larger Than K

---

## Tags

#leetcode #dynamic-programming #kadane #matrix #2d-array #interview #google
