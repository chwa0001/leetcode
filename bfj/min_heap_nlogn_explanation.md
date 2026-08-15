# Min Heap Implementation — `O(n log n)` Build by Insertion

## What Is a Min Heap?

A **min heap** is a binary tree structure where:

> The smallest value is always at the root.

In array form, the root is stored at index `0`.

Example:

```python
[1, 2, 8, 5, 3]
```

This represents the tree:

```text
        1
      /   \
     2     8
    / \
   5   3
```

The heap property is:

```text
parent <= child
```

So every parent node must be smaller than or equal to its children.

---

## Full Code

```python
class MinHeap:
    def __init__(self):
        self.heap = []

    def push(self, val):
        self.heap.append(val)
        self._sift_up(len(self.heap) - 1)

    def pop(self):
        if not self.heap:
            return None

        if len(self.heap) == 1:
            return self.heap.pop()

        root = self.heap[0]

        # Move last element to root
        self.heap[0] = self.heap.pop()

        # Restore heap property
        self._sift_down(0)

        return root

    def peek(self):
        if not self.heap:
            return None
        return self.heap[0]

    def _sift_up(self, index):
        while index > 0:
            parent = (index - 1) // 2

            if self.heap[parent] <= self.heap[index]:
                break

            self.heap[parent], self.heap[index] = self.heap[index], self.heap[parent]
            index = parent

    def _sift_down(self, index):
        n = len(self.heap)

        while True:
            left = 2 * index + 1
            right = 2 * index + 2
            smallest = index

            if left < n and self.heap[left] < self.heap[smallest]:
                smallest = left

            if right < n and self.heap[right] < self.heap[smallest]:
                smallest = right

            if smallest == index:
                break

            self.heap[index], self.heap[smallest] = self.heap[smallest], self.heap[index]
            index = smallest
```

---

## How the Heap Is Stored

We do **not** create actual tree nodes.

Instead, the heap is stored as a Python list:

```python
self.heap = []
```

For any index `i`:

```python
parent = (i - 1) // 2
left_child = 2 * i + 1
right_child = 2 * i + 2
```

Example:

```python
heap = [1, 2, 8, 5, 3]
```

Index mapping:

```text
index:  0  1  2  3  4
value:  1  2  8  5  3
```

For index `1`, value `2`:

```python
left_child = 2 * 1 + 1 = 3   # value 5
right_child = 2 * 1 + 2 = 4  # value 3
```

So value `2` has children `5` and `3`.

---

## `push(val)`

```python
def push(self, val):
    self.heap.append(val)
    self._sift_up(len(self.heap) - 1)
```

This inserts a new value into the heap.

Steps:

1. Add the value at the end of the list.
2. Move it upward until the heap property is restored.

Example:

```python
heap = [1, 3, 8, 5]
push(2)
```

After appending `2`:

```python
[1, 3, 8, 5, 2]
```

Tree form:

```text
        1
      /   \
     3     8
    / \
   5   2
```

`2` is smaller than its parent `3`, so we swap them:

```python
[1, 2, 8, 5, 3]
```

Now the heap is valid again.

---

## `_sift_up(index)`

```python
def _sift_up(self, index):
    while index > 0:
        parent = (index - 1) // 2

        if self.heap[parent] <= self.heap[index]:
            break

        self.heap[parent], self.heap[index] = self.heap[index], self.heap[parent]
        index = parent
```

This function fixes the heap after insertion.

Logic:

```text
while current node is smaller than parent:
    swap current node with parent
```

Why is it `O(log n)`?

Because the heap is a complete binary tree. Each swap moves the node up one level.

The height of a heap with `n` elements is:

```text
log n
```

So `push()` takes:

```text
O(log n)
```

---

## `pop()`

```python
def pop(self):
    if not self.heap:
        return None

    if len(self.heap) == 1:
        return self.heap.pop()

    root = self.heap[0]

    self.heap[0] = self.heap.pop()

    self._sift_down(0)

    return root
```

This removes and returns the smallest value.

Because this is a min heap, the smallest value is always at:

```python
self.heap[0]
```

Example:

```python
heap = [1, 2, 8, 5, 3]
pop()
```

Step 1: Save the root.

```python
root = 1
```

Step 2: Move the last element to the root.

Before:

```python
[1, 2, 8, 5, 3]
```

Remove `3` and put it at index `0`:

```python
[3, 2, 8, 5]
```

Now the heap is invalid because `3 > 2`.

Step 3: Sift down from index `0`.

Swap `3` with the smaller child `2`:

```python
[2, 3, 8, 5]
```

Now the heap is valid again.

Step 4: Return the original root:

```python
return 1
```

---

## `_sift_down(index)`

```python
def _sift_down(self, index):
    n = len(self.heap)

    while True:
        left = 2 * index + 1
        right = 2 * index + 2
        smallest = index

        if left < n and self.heap[left] < self.heap[smallest]:
            smallest = left

        if right < n and self.heap[right] < self.heap[smallest]:
            smallest = right

        if smallest == index:
            break

        self.heap[index], self.heap[smallest] = self.heap[smallest], self.heap[index]
        index = smallest
```

This function fixes the heap after removing the root.

At each step, it compares the current node with its left and right children.

It finds the smallest among:

```text
current node
left child
right child
```

If one child is smaller, swap with the smaller child.

Example:

```python
[3, 2, 8, 5]
```

At index `0`, the value is `3`.

Children:

```text
left child = 2
right child = 8
```

The smallest value is `2`, so swap:

```python
[2, 3, 8, 5]
```

Now index moves to where `3` went.

Its child is `5`.

Since:

```python
3 <= 5
```

we stop.

Runtime:

```text
O(log n)
```

because the value moves down at most the height of the heap.

---

## `peek()`

```python
def peek(self):
    if not self.heap:
        return None
    return self.heap[0]
```

This returns the smallest value without removing it.

Since the smallest value is always at index `0`, this is:

```text
O(1)
```

---

## Full Example Walkthrough

```python
nums = [5, 2, 8, 1, 3]

heap = MinHeap()

for num in nums:
    heap.push(num)
```

Insert `5`:

```python
[5]
```

Insert `2`:

```python
[5, 2]
```

Since `2 < 5`, swap:

```python
[2, 5]
```

Insert `8`:

```python
[2, 5, 8]
```

Insert `1`:

```python
[2, 5, 8, 1]
```

Since `1 < 5`, swap:

```python
[2, 1, 8, 5]
```

Since `1 < 2`, swap again:

```python
[1, 2, 8, 5]
```

Insert `3`:

```python
[1, 2, 8, 5, 3]
```

Now if we keep popping:

```python
print(heap.pop())  # 1
print(heap.pop())  # 2
print(heap.pop())  # 3
print(heap.pop())  # 5
print(heap.pop())  # 8
```

The heap returns values in ascending order.

---

## Runtime Summary

| Operation | Runtime | Explanation |
|---|---:|---|
| `push()` | `O(log n)` | New value may move up the height of the heap |
| `pop()` | `O(log n)` | Root replacement may move down the height of the heap |
| `peek()` | `O(1)` | Smallest value is directly at index `0` |
| Insert `n` values one by one | `O(n log n)` | `n` pushes, each `O(log n)` |

This part:

```python
for num in nums:
    heap.push(num)
```

has runtime:

```text
O(n log n)
```

because each insertion costs `O(log n)`.

---

## LeetCode Version Using `heapq`

For LeetCode, you usually do not need to implement a heap manually.

Python has a built-in min heap library called `heapq`.

```python
import heapq

nums = [5, 2, 8, 1, 3]

heap = []

for num in nums:
    heapq.heappush(heap, num)

while heap:
    print(heapq.heappop(heap))
```

Output:

```text
1
2
3
5
8
```

Runtime:

```text
heappush: O(log n)
heappop: O(log n)
heap[0]: O(1)
```

---

## Key Takeaways

- A min heap always keeps the smallest value at index `0`.
- `push()` adds a value and uses `_sift_up()`.
- `pop()` removes the smallest value and uses `_sift_down()`.
- Heap operations are efficient because the heap height is `log n`.
- Building a heap by inserting `n` elements one by one is `O(n log n)`.
- Python's `heapq` is the standard heap library for LeetCode.
