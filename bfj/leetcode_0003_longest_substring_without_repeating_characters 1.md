---
title: "LeetCode 3 - Longest Substring Without Repeating Characters"
tags:
  - leetcode
  - sliding-window
  - hash-map
  - two-pointers
  - string
difficulty: Medium
pattern: Sliding Window
created: 2026-05-27
---

# LeetCode 3 - Longest Substring Without Repeating Characters

## Problem

Given a string `s`, find the length of the longest substring without duplicate characters.

A **substring** must be continuous.

Examples:

```text
Input:  s = "abcabcbb"
Output: 3
Explanation: "abc", "bca", and "cab" are all valid answers.

Input:  s = "bbbbb"
Output: 1
Explanation: The longest substring without duplicates is "b".

Input:  s = "pwwkew"
Output: 3
Explanation: "wke" is valid. "pwke" is not valid because it is a subsequence, not a substring.
```

---

## Core Idea

Use a **sliding window** to maintain a valid substring with no duplicate characters.

The window is:

```text
s[left : right + 1]
```

where:

- `left` is the start of the current valid window
- `right` is the current character being processed
- `dictele` stores the most recent index of each character
- `res` stores the maximum valid window length seen so far

The key idea is:

> When we see a repeated character inside the current window, move `left` to one position after the previous occurrence.

---

## Why Sliding Window Works

We want the longest continuous substring without duplicate characters.

A brute force solution checks every substring and verifies whether it has duplicates, which is too slow.

Instead, sliding window works because:

1. We scan each character from left to right.
2. We keep the current window valid.
3. When a duplicate appears inside the current window, we shrink the window from the left.
4. We never move `left` backward.

This gives an efficient `O(n)` solution.

---

## Important Window Invariant

At every step after updating `left`, the current window should contain no duplicate characters:

```text
s[left : right + 1]
```

is always a valid substring without repeated characters.

This invariant is the heart of the solution.

---

## Your Solution

```python
class Solution:
    def lengthOfLongestSubstring(self, s: str) -> int:
        dictele = {}
        left = right = 0

        res = 0
        while right < len(s):
            r = s[right]
            if r not in dictele:
                index = None
            else:
                index = dictele[r]

            if index is not None and left <= index < right:
                left = index + 1

            res = max(res, right - left + 1)

            dictele[r] = right
            right += 1

        return res
```

---

## Step-by-Step Explanation

### 1. Initialize the window

```python
dictele = {}
left = right = 0
res = 0
```

Meaning:

- `dictele`: maps each character to its latest index
- `left`: left boundary of the current window
- `right`: right boundary of the current window
- `res`: best answer so far

---

### 2. Expand the right boundary

```python
while right < len(s):
    r = s[right]
```

Each loop processes one new character.

The window tries to include `s[right]`.

---

### 3. Check whether the character appeared before

```python
if r not in dictele:
    index = None
else:
    index = dictele[r]
```

If `r` has appeared before, `index` is the previous position of `r`.

But this does **not automatically mean** there is a duplicate inside the current window.

Why?

Because the previous occurrence may already be outside the current window.

---

### 4. Only move `left` if the duplicate is inside the current window

```python
if index is not None and left <= index < right:
    left = index + 1
```

This condition is very important.

It checks:

```text
left <= index < right
```

Meaning:

> The previous occurrence of `r` is inside the current window.

If so, we must move `left` to remove the duplicate:

```python
left = index + 1
```

This keeps the window valid.

---

## Why We Need `left <= index`

Example:

```text
s = "abba"
```

Walkthrough:

```text
right = 0, char = 'a'
window = "a", res = 1

right = 1, char = 'b'
window = "ab", res = 2

right = 2, char = 'b'
duplicate 'b' at index 1
move left to 2
window = "b", res = 2

right = 3, char = 'a'
previous 'a' is at index 0
but left = 2
index 0 is outside current window
do not move left backward
window = "ba", res = 2
```

If we moved `left` back to `index + 1 = 1`, the window would become invalid logic.

So the rule is:

> Only update `left` when the previous occurrence is inside the current window.

---

## 5. Update the answer

```python
res = max(res, right - left + 1)
```

The current window length is:

```python
right - left + 1
```

If it is larger than previous best, update `res`.

---

## 6. Update the latest index of the character

```python
dictele[r] = right
right += 1
```

After processing `r`, record its latest position.

This is important because future duplicates should compare against the most recent occurrence.

---

## Dry Run: `s = "abcabcbb"`

| right | char | previous index | left before | left after | current window | res |
|---:|:---:|---:|---:|---:|:---|---:|
| 0 | a | None | 0 | 0 | a | 1 |
| 1 | b | None | 0 | 0 | ab | 2 |
| 2 | c | None | 0 | 0 | abc | 3 |
| 3 | a | 0 | 0 | 1 | bca | 3 |
| 4 | b | 1 | 1 | 2 | cab | 3 |
| 5 | c | 2 | 2 | 3 | abc | 3 |
| 6 | b | 4 | 3 | 5 | cb | 3 |
| 7 | b | 6 | 5 | 7 | b | 3 |

Final answer:

```python
3
```

---

## Cleaner Version of Your Code

Your solution is correct. It can be written slightly more compactly:

```python
class Solution:
    def lengthOfLongestSubstring(self, s: str) -> int:
        last_seen = {}
        left = 0
        res = 0

        for right, char in enumerate(s):
            if char in last_seen and last_seen[char] >= left:
                left = last_seen[char] + 1

            res = max(res, right - left + 1)
            last_seen[char] = right

        return res
```

The logic is the same as your solution.

Main simplification:

```python
last_seen[char] >= left
```

is enough because `right` is always the current index, and the previous index must be less than `right`.

---

## Template for This Pattern

Use this pattern when:

- You need the longest or shortest substring/subarray
- The substring/subarray must satisfy a condition
- You can maintain the condition while moving `left` and `right`

General sliding window template:

```python
left = 0
res = 0
state = {}

for right in range(len(s)):
    # 1. Add s[right] into the window

    # 2. If the window becomes invalid, move left

    # 3. Update the answer

return res
```

For this problem:

```python
left = 0
last_seen = {}
res = 0

for right, char in enumerate(s):
    if char in last_seen and last_seen[char] >= left:
        left = last_seen[char] + 1

    res = max(res, right - left + 1)
    last_seen[char] = right
```

---

## Complexity

### Time Complexity

```text
O(n)
```

Each character is processed once by `right`.

The `left` pointer only moves forward and never moves backward.

### Space Complexity

```text
O(min(n, charset size))
```

The hash map stores the latest index of characters.

For English letters, digits, symbols, and spaces, this is bounded by the character set size.

---

## Common Mistakes

### Mistake 1: Moving `left` backward

Wrong idea:

```python
left = last_seen[char] + 1
```

without checking whether `last_seen[char] >= left`.

This fails for cases like:

```text
"abba"
```

Correct:

```python
if char in last_seen and last_seen[char] >= left:
    left = last_seen[char] + 1
```

---

### Mistake 2: Confusing substring and subsequence

Substring must be continuous.

For:

```text
"pwwkew"
```

Correct answer is:

```text
"wke"
```

Not:

```text
"pwke"
```

because `"pwke"` skips a character and is only a subsequence.

---

### Mistake 3: Updating the hash map too early

You should update the answer before replacing the latest index:

```python
res = max(res, right - left + 1)
last_seen[char] = right
```

If you update the dictionary too early, you may overwrite the previous index before using it correctly.

---

## Key Takeaway

The core of this problem is not just using a hash map.

The real key is maintaining this valid window:

```text
s[left : right + 1]
```

Whenever the current character already exists inside the window, move `left` to remove the old occurrence.

Remember this rule:

```python
if char in last_seen and last_seen[char] >= left:
    left = last_seen[char] + 1
```

That single condition prevents duplicates and prevents `left` from moving backward.

---

## Review Checklist

Before submitting, check:

- [ ] Did I use a sliding window?
- [ ] Did I store the last seen index of each character?
- [ ] Did I only move `left` when the duplicate is inside the current window?
- [ ] Did I update `res` using `right - left + 1`?
- [ ] Did I handle empty string correctly?
- [ ] Did I test `"abba"`?

---

## Related Problems

- [[LeetCode 76 - Minimum Window Substring]]
- [[LeetCode 438 - Find All Anagrams in a String]]
- [[LeetCode 567 - Permutation in String]]
- [[LeetCode 424 - Longest Repeating Character Replacement]]
- [[LeetCode 209 - Minimum Size Subarray Sum]]
