---
title: "148. Sort List"
leetcode_id: 148
difficulty: Medium
pattern: "Divide and Conquer"
tags:
  - leetcode/medium
  - pattern/divide-and-conquer
  - google-interview
---

# 148. Sort List

**Difficulty:** Medium  
**Pattern:** [[Divide and Conquer]]  
**LeetCode:** https://leetcode.com/problems/sort-list/

## Core Idea

Use the **Divide and Conquer** pattern. The goal is to recognize the invariant, state, or data structure that makes the brute-force search unnecessary.

## Step-by-Step Guidance

1. Use merge sort because linked lists can be split and merged efficiently.
2. Find middle with slow/fast pointers.
3. Cut the list into two halves.
4. Recursively sort each half.
5. Merge two sorted linked lists.

## Complexity

Time: O(n log n). Space: O(log n) recursion.

## Final Python Code

```python
from typing import Optional

class Solution:
    def sortList(self, head: Optional['ListNode']) -> Optional['ListNode']:
        if not head or not head.next:
            return head

        slow, fast = head, head.next
        while fast and fast.next:
            slow = slow.next
            fast = fast.next.next

        mid = slow.next
        slow.next = None

        left = self.sortList(head)
        right = self.sortList(mid)

        dummy = ListNode(0)
        cur = dummy
        while left and right:
            if left.val <= right.val:
                cur.next = left
                left = left.next
            else:
                cur.next = right
                right = right.next
            cur = cur.next
        cur.next = left or right
        return dummy.next
```

## Interview Notes

- Before coding, explain the key invariant clearly.
- State why the algorithm is optimal for the expected constraints.
- Walk through one small example manually.
- Mention edge cases such as empty input, duplicates, boundaries, or disconnected components where relevant.
