# LeetCode 2 — Add Two Numbers Recursion Solution

## Problem

You are given two non-empty linked lists representing two non-negative integers.

The digits are stored in **reverse order**, and each node contains a single digit.

Return the sum as a linked list.

## Example

```text
Input:  l1 = [2,4,3], l2 = [5,6,4]
Output: [7,0,8]
```

Explanation:

```text
l1 = [2,4,3] means 342
l2 = [5,6,4] means 465
342 + 465 = 807
Result = [7,0,8]
```

---

## Key Idea

Because the digits are already stored in **reverse order**, we can add the linked lists from head to tail directly.

This is exactly the same as normal column addition from right to left:

```text
  342
+ 465
-----
  807
```

But in linked list form, we see the digits like this:

```text
2 -> 4 -> 3
5 -> 6 -> 4
```

So we add:

```text
2 + 5 = 7
4 + 6 = 10, write 0 carry 1
3 + 4 + 1 = 8
```

Result:

```text
7 -> 0 -> 8
```

---

## Recursive Thinking

At each recursive call, we process one pair of nodes.

For every step:

```python
total = val1 + val2 + carry
current_digit = total % 10
next_carry = total // 10
```

Then recursively process the next nodes.

### Base Case

Stop recursion only when:

```python
not n1 and not n2 and carry == 0
```

This means:

- `l1` is finished
- `l2` is finished
- no carry remains

If there is still a carry, we must create one more node.

Example:

```text
[9] + [9] = [8,1]
```

Because:

```text
9 + 9 = 18
write 8, carry 1
then create final node 1
```

---

## Python Recursion Solution

```python
# Definition for singly-linked list.
# class ListNode:
#     def __init__(self, val=0, next=None):
#         self.val = val
#         self.next = next

class Solution:
    def addTwoNumbers(
        self,
        l1: Optional[ListNode],
        l2: Optional[ListNode]
    ) -> Optional[ListNode]:

        def dfs(n1, n2, carry):
            # Base case: both lists ended and no carry left
            if not n1 and not n2 and carry == 0:
                return None

            val1 = n1.val if n1 else 0
            val2 = n2.val if n2 else 0

            total = val1 + val2 + carry

            node = ListNode(total % 10)

            next1 = n1.next if n1 else None
            next2 = n2.next if n2 else None

            node.next = dfs(next1, next2, total // 10)

            return node

        return dfs(l1, l2, 0)
```

---

## Dry Run

Input:

```python
l1 = [2,4,3]
l2 = [5,6,4]
```

### Step 1

```text
n1 = 2, n2 = 5, carry = 0
```

```python
total = 2 + 5 + 0 = 7
node = ListNode(7)
carry = 0
```

Current result:

```text
7
```

---

### Step 2

```text
n1 = 4, n2 = 6, carry = 0
```

```python
total = 4 + 6 + 0 = 10
node = ListNode(0)
carry = 1
```

Current result:

```text
7 -> 0
```

---

### Step 3

```text
n1 = 3, n2 = 4, carry = 1
```

```python
total = 3 + 4 + 1 = 8
node = ListNode(8)
carry = 0
```

Current result:

```text
7 -> 0 -> 8
```

---

### Step 4

```text
n1 = None, n2 = None, carry = 0
```

Base case reached, return `None`.

Final result:

```text
7 -> 0 -> 8
```

---

## Why This Works

Each recursive call is responsible for one digit position.

Because the list is reversed, the first node represents the ones place, the second node represents the tens place, and so on.

So recursion naturally moves from lower digit to higher digit.

The carry is passed into the next recursive call, just like manual addition.

---

## Edge Cases

### Case 1: Different Length Lists

```text
l1 = [9,9,9]
l2 = [1]
```

Process:

```text
9 + 1 = 10 -> digit 0, carry 1
9 + 0 + 1 = 10 -> digit 0, carry 1
9 + 0 + 1 = 10 -> digit 0, carry 1
final carry = 1
```

Result:

```text
[0,0,0,1]
```

---

### Case 2: Final Carry

```text
l1 = [9]
l2 = [9]
```

Result:

```text
[8,1]
```

---

### Case 3: Both Lists Are Zero

```text
l1 = [0]
l2 = [0]
```

Result:

```text
[0]
```

---

## Complexity

Let:

```text
n = length of l1
m = length of l2
```

### Time Complexity

```text
O(max(n, m))
```

We visit each node once.

### Space Complexity

```text
O(max(n, m))
```

This is because of the recursion call stack and the output linked list.

If only counting extra recursion stack space, it is also:

```text
O(max(n, m))
```

---

## Common Mistakes

### Mistake 1: Forgetting the Final Carry

Wrong base case:

```python
if not n1 and not n2:
    return None
```

This fails for cases like:

```text
[9] + [9]
```

Because the final carry `1` still needs to become a new node.

Correct base case:

```python
if not n1 and not n2 and carry == 0:
    return None
```

---

### Mistake 2: Not Handling Different Lengths

If one linked list is shorter, treat the missing node value as `0`.

```python
val1 = n1.val if n1 else 0
val2 = n2.val if n2 else 0
```

---

### Mistake 3: Thinking We Need to Reverse the Linked List

We do **not** need to reverse anything.

The problem already stores digits in reverse order, which is exactly what we need for addition from low digit to high digit.

---

## Mental Template

For linked list addition problems:

```text
1. Use a carry variable.
2. Add current node values plus carry.
3. Current node value = total % 10.
4. Next carry = total // 10.
5. Move to next nodes.
6. Continue until both lists end and carry is 0.
```

---

## Iterative vs Recursive

The iterative solution is usually preferred in interviews because it avoids recursion stack overhead.

However, the recursive version is very clean and useful for understanding the logic.

| Approach | Pros | Cons |
|---|---|---|
| Iterative | More memory-safe, common in interviews | Slightly more boilerplate with dummy node |
| Recursive | Clean and elegant | Uses recursion stack |

---

## Final Takeaway

The most important insight is:

> Since the digits are already reversed, we can add from head to tail directly while carrying the overflow to the next recursive call.
