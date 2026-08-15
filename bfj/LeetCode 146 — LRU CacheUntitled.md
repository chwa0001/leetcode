
## What is LRU?

LRU = **Least Recently Used**

Meaning:

> When the cache is full, remove the item that has not been used for the longest time.

---

# Example

Capacity:

```text
capacity = 3
```

Current cache:

```text
[1, 2, 3]
```

Suppose access order is:

```text
use 1
use 3
```

Then the recency order becomes:

```text
2 -> least recently used
1
3 -> most recently used
```

Now insert:

```text
put(4)
```

Cache is already full.

So remove:

```text
2
```

Final cache:

```text
[1, 3, 4]
```

---

# Real World Analogy

Think about:

- Browser tabs
- Phone memory
- CPU cache
- Redis cache
- Database cache

Recently used items stay.

Unused items get evicted first.

This works because of:

## Temporal Locality

> Recently accessed data is likely to be accessed again soon.

---

# Why Normal Dictionary Cannot Solve It

Dictionary gives:

```python
cache[key]
```

Lookup is:

```text
O(1)
```

But dictionary cannot efficiently answer:

```text
Which key is least recently used?
```

If we track timestamps manually:

```python
min(last_used_time)
```

That becomes:

```text
O(n)
```

Too slow.

---

# Core Idea

LRU combines:

1. HashMap
2. Doubly Linked List

---

# 1. HashMap

```python
cache[key] = node
```

Purpose:

```text
O(1) lookup by key
```

---

# 2. Doubly Linked List

Purpose:

```text
Maintain usage order
```

Structure:

```text
LRU <-> ... <-> MRU
```

Usually:

```text
head = least recently used
tail = most recently used
```

---

# Why Doubly Linked List?

Because removal is O(1).

Each node already has:

```python
node.prev
node.next
```

So removing a node is:

```python
prev.next = next
next.prev = prev
```

No traversal needed.

---

# Core Operations

## get(key)

When a key is accessed:

```text
Move node to tail
```

Because it becomes:

```text
Most Recently Used
```

---

## put(key, value)

Insert/update key.

Move it to tail.

If cache exceeds capacity:

```text
Remove head.next
```

Because it is the least recently used node.

---

# Visual Example

Initial:

```text
head <-> 1 <-> 2 <-> 3 <-> tail
```

Meaning:

```text
1 = least recent
3 = most recent
```

---

## get(2)

Move 2 to the right:

```text
head <-> 1 <-> 3 <-> 2 <-> tail
```

Now:

```text
2 = most recent
```

---

## put(4)

Capacity exceeded.

Remove leftmost node:

```text
remove 1
```

Final:

```text
head <-> 3 <-> 2 <-> 4 <-> tail
```

---

# Time Complexity

| Operation | Complexity |
|---|---|
| get | O(1) |
| put | O(1) |
| remove | O(1) |
| insert | O(1) |

---

# Key Interview Insight

```text
HashMap:
    key -> node

Doubly Linked List:
    maintain recency order
```

Together:

```text
get     => O(1)
put     => O(1)
evict   => O(1)
```

This is the entire purpose of the LRU Cache design.

---

# Python Implementation

```python
class Node:
    def __init__(self, key=0, val=0):
        self.key = key
        self.val = val
        self.prev = None
        self.next = None


class LRUCache:

    def __init__(self, capacity: int):
        self.capacity = capacity
        self.cache = {}

        # dummy nodes
        self.left = Node()   # LRU side
        self.right = Node()  # MRU side

        self.left.next = self.right
        self.right.prev = self.left

    def remove(self, node):
        prev_node = node.prev
        next_node = node.next

        prev_node.next = next_node
        next_node.prev = prev_node

    def insert_to_right(self, node):
        prev_node = self.right.prev

        prev_node.next = node
        node.prev = prev_node

        node.next = self.right
        self.right.prev = node

    def get(self, key: int) -> int:
        if key not in self.cache:
            return -1

        node = self.cache[key]

        # move to MRU
        self.remove(node)
        self.insert_to_right(node)

        return node.val

    def put(self, key: int, value: int) -> None:

        if key in self.cache:
            old_node = self.cache[key]
            self.remove(old_node)

        node = Node(key, value)
        self.cache[key] = node

        self.insert_to_right(node)

        if len(self.cache) > self.capacity:
            lru = self.left.next

            self.remove(lru)

            del self.cache[lru.key]
```

---

# Pattern Recognition

This problem teaches:

- HashMap + Linked List hybrid design
- O(1) cache eviction
- State ordering problems
- Systems design fundamentals

Very common in:

- Redis
- Operating Systems
- Database engines
- CDN caching
- Browser caching
- Distributed systems