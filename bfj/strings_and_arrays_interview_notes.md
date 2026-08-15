# Strings & Arrays Interview Notes

## Overview

This note covers four common **Strings & Arrays** interview problems:

1. Reverse a string using recursion
2. Find the first non-repeated character
3. Find the longest consecutive subsequence in an array
4. Find the median of two sorted arrays

---

# 1. Reverse a String Using Recursion

## Problem

Given a string, return the reversed string using recursion.

Example:

```python
s = "hello"
```

Output:

```python
"olleh"
```

---

## Basic Recursive Idea

Take the first character, recursively reverse the rest of the string, then append the first character to the end.

```python
def reverse_string(s: str) -> str:
    if len(s) <= 1:
        return s

    return reverse_string(s[1:]) + s[0]
```

---

## Example Walkthrough

```text
reverse_string("hello")
= reverse_string("ello") + "h"
= reverse_string("llo") + "e" + "h"
= reverse_string("lo") + "l" + "e" + "h"
= reverse_string("o") + "l" + "l" + "e" + "h"
= "o" + "l" + "l" + "e" + "h"
= "olleh"
```

---

## Complexity

```text
Time: O(n^2)
Space: O(n)
```

Why `O(n^2)`?

Because `s[1:]` creates a new substring at each recursive call.

---

## Better Recursive Version Using Two Pointers

```python
def reverse_string(s: str) -> str:
    chars = list(s)

    def helper(left: int, right: int) -> None:
        if left >= right:
            return

        chars[left], chars[right] = chars[right], chars[left]
        helper(left + 1, right - 1)

    helper(0, len(chars) - 1)
    return "".join(chars)
```

---

## Complexity

```text
Time: O(n)
Space: O(n)
```

The space is `O(n)` because of the character list and recursion stack.

---

# 2. First Non-Repeated Character

## Problem

Given a string, return the first character that appears only once.

Example:

```python
s = "leetcode"
```

Output:

```python
"l"
```

Example:

```python
s = "aabbccde"
```

Output:

```python
"d"
```

---

## Pattern

Use a **hashmap / frequency counter**.

---

## Idea

1. Count each character.
2. Scan the string from left to right.
3. Return the first character whose count is `1`.

---

## Python Solution

```python
from collections import Counter

def first_non_repeated_char(s: str) -> str:
    count = Counter(s)

    for ch in s:
        if count[ch] == 1:
            return ch

    return ""
```

---

## Manual Dictionary Version

```python
def first_non_repeated_char(s: str) -> str:
    count = {}

    for ch in s:
        count[ch] = count.get(ch, 0) + 1

    for ch in s:
        if count[ch] == 1:
            return ch

    return ""
```

---

## Complexity

```text
Time: O(n)
Space: O(k)
```

Where `k` is the number of unique characters.

If the input only contains lowercase English letters, then `k <= 26`, so space can be considered `O(1)`.

---

# 3. Longest Consecutive Subsequence in an Array

## Problem

Given an unsorted integer array, return the length of the longest consecutive sequence.

Example:

```python
nums = [100, 4, 200, 1, 3, 2]
```

The longest consecutive sequence is:

```text
1, 2, 3, 4
```

Output:

```python
4
```

---

## Pattern

Use a **hash set**.

---

## Key Insight

Only start counting from a number if it is the beginning of a sequence.

A number `num` is the beginning of a sequence when:

```python
num - 1 not in num_set
```

For example:

```python
nums = [100, 4, 200, 1, 3, 2]
```

After converting to a set:

```python
{1, 2, 3, 4, 100, 200}
```

Only `1`, `100`, and `200` are valid starting points.

`2`, `3`, and `4` are not starting points because they have previous numbers.

---

## Optimal Python Solution

```python
def longest_consecutive(nums: list[int]) -> int:
    num_set = set(nums)
    longest = 0

    for num in num_set:
        if num - 1 not in num_set:
            current = num
            length = 1

            while current + 1 in num_set:
                current += 1
                length += 1

            longest = max(longest, length)

    return longest
```

---

## Example Walkthrough

Input:

```python
nums = [100, 4, 200, 1, 3, 2]
```

Set:

```python
{1, 2, 3, 4, 100, 200}
```

Start from `1`:

```text
1 -> 2 -> 3 -> 4
length = 4
```

Start from `100`:

```text
100
length = 1
```

Start from `200`:

```text
200
length = 1
```

Answer:

```python
4
```

---

## Why Duplicates Do Not Matter

Example:

```python
nums = [0, 1, 1, 2]
```

After converting to a set:

```python
{0, 1, 2}
```

The longest consecutive sequence is:

```text
0, 1, 2
```

Output:

```python
3
```

Duplicates do not extend a consecutive sequence.

---

## Edge Case

```python
nums = []
```

Output:

```python
0
```

The code handles this because `longest` starts as `0`.

---

## Complexity

```text
Time: O(n)
Space: O(n)
```

Each number is visited at most a constant number of times.

---

# 4. Median of Two Sorted Arrays

## Problem

Given two sorted arrays, return the median of the combined sorted array.

Example:

```python
nums1 = [1, 3]
nums2 = [2]
```

Combined array:

```python
[1, 2, 3]
```

Output:

```python
2.0
```

---

# Simple Merge Solution

## Idea

Use the merge step from merge sort.

1. Merge the two sorted arrays.
2. Find the middle element.
3. If the total length is even, return the average of the two middle elements.

---

## Python Solution

```python
def find_median_sorted_arrays(nums1: list[int], nums2: list[int]) -> float:
    merged = []
    i = j = 0

    while i < len(nums1) and j < len(nums2):
        if nums1[i] <= nums2[j]:
            merged.append(nums1[i])
            i += 1
        else:
            merged.append(nums2[j])
            j += 1

    merged.extend(nums1[i:])
    merged.extend(nums2[j:])

    n = len(merged)

    if n % 2 == 1:
        return float(merged[n // 2])
    else:
        return (merged[n // 2 - 1] + merged[n // 2]) / 2
```

---

## Complexity

```text
Time: O(m + n)
Space: O(m + n)
```

This is easy to understand but not optimal.

---

# Optimal Binary Search Solution

## Pattern

Use **binary search on partition**.

This is one of the classic hard binary search problems.

---

## Core Idea

We want to split both arrays into two halves:

```text
left half | right half
```

The partition is correct when:

```text
max(left half) <= min(right half)
```

More specifically:

```python
Aleft <= Bright and Bleft <= Aright
```

---

## Why Search the Smaller Array?

We binary search only the smaller array to ensure:

```text
Time: O(log(min(m, n)))
```

This also avoids index boundary problems.

---

## Python Solution

```python
def find_median_sorted_arrays(nums1: list[int], nums2: list[int]) -> float:
    A, B = nums1, nums2

    # Always binary search the smaller array
    if len(A) > len(B):
        A, B = B, A

    total = len(A) + len(B)
    half = total // 2

    left, right = 0, len(A) - 1

    while True:
        i = (left + right) // 2
        j = half - i - 2

        Aleft = A[i] if i >= 0 else float("-inf")
        Aright = A[i + 1] if i + 1 < len(A) else float("inf")

        Bleft = B[j] if j >= 0 else float("-inf")
        Bright = B[j + 1] if j + 1 < len(B) else float("inf")

        # Correct partition
        if Aleft <= Bright and Bleft <= Aright:
            if total % 2 == 1:
                return float(min(Aright, Bright))
            else:
                return (max(Aleft, Bleft) + min(Aright, Bright)) / 2

        # Aleft is too large, move left
        elif Aleft > Bright:
            right = i - 1

        # Bleft is too large, move right in A
        else:
            left = i + 1
```

---

## Example Walkthrough

Input:

```python
nums1 = [1, 3]
nums2 = [2]
```

Use smaller array as `A`:

```python
A = [2]
B = [1, 3]
```

Total length:

```python
total = 3
half = 1
```

Try partition:

```text
A left:  []
A right: [2]

B left:  [1]
B right: [3]
```

Check:

```text
Aleft <= Bright
-inf <= 3  yes

Bleft <= Aright
1 <= 2     yes
```

Correct partition.

Because total length is odd:

```python
median = min(Aright, Bright)
median = min(2, 3)
median = 2
```

---

## Complexity

```text
Time: O(log(min(m, n)))
Space: O(1)
```

---

# Interview Priority

## Most Important

1. Longest consecutive sequence
2. Median of two sorted arrays
3. First non-repeated character
4. Reverse string using recursion

---

## Why This Priority?

### Longest Consecutive Sequence

Very common hash set problem. It tests whether you know how to avoid sorting and achieve `O(n)`.

### Median of Two Sorted Arrays

Classic hard binary search problem. It tests boundary handling and partition logic.

### First Non-Repeated Character

Common hashmap/string problem. It is easy but frequently used as a warm-up.

### Reverse String Recursion

Good for recursion basics, but less important than the others for senior-level interviews.

---

# Summary Table

| Problem | Pattern | Best Time | Space |
|---|---|---:|---:|
| Reverse string recursively | Recursion / Two pointers | O(n) | O(n) |
| First non-repeated character | Hashmap / Counter | O(n) | O(k) |
| Longest consecutive subsequence | Hash set | O(n) | O(n) |
| Median of two sorted arrays | Binary search partition | O(log(min(m,n))) | O(1) |

---

# Key Takeaways

## Reverse String

Use recursion to understand call stack behavior.

## First Non-Repeated Character

Use frequency counting, then scan again in original order.

## Longest Consecutive Sequence

Use a set and only start from the beginning of a sequence.

## Median of Two Sorted Arrays

Think in terms of partitioning two arrays, not merging them.

The correct partition condition is:

```python
Aleft <= Bright and Bleft <= Aright
```
