# LeetCode 17 - Letter Combinations of a Phone Number

## Problem

Given a string containing digits from `2-9`, return all possible letter combinations that the number could represent.

Phone keypad mapping:

```python
2 -> abc
3 -> def
4 -> ghi
5 -> jkl
6 -> mno
7 -> pqrs
8 -> tuv
9 -> wxyz
```

Example:

```text
Input: digits = "23"
Output: ["ad", "ae", "af", "bd", "be", "bf", "cd", "ce", "cf"]
```

---

## Core Idea

This problem is a classic **backtracking / DFS** problem.

For each digit, choose one possible letter, then move to the next digit.

For example:

```text
digits = "23"

2 -> a b c
3 -> d e f
```

The combinations are:

```text
ad ae af
bd be bf
cd ce cf
```

---

## Your Iterative Stack Solution

Your solution uses a stack, so it is an **iterative DFS** approach.

```python
from typing import List

class Solution:
    def letterCombinations(self, digits: str) -> List[str]:
        if not digits:
            return []

        num_to_letters = {
            '2': 'abc',
            '3': 'def',
            '4': 'ghi',
            '5': 'jkl',
            '6': 'mno',
            '7': 'pqrs',
            '8': 'tuv',
            '9': 'wxyz'
        }

        stack = []
        answer = []
        num_length = len(digits)

        stack.append("")

        while len(stack) > 0:
            current = stack.pop()

            if len(current) == num_length:
                answer.append(current)
            else:
                current_num_index = len(current)
                num_letters = num_to_letters[digits[current_num_index]]

                for letter in num_letters:
                    stack.append(current + letter)

        return answer
```

---

## Important Edge Case

If `digits = ""`, the expected answer is:

```python
[]
```

Without this check:

```python
if not digits:
    return []
```

your code would return:

```python
[""]
```

Why?

Because the stack starts as:

```python
stack = [""]
```

Then:

```python
len(current) == num_length
```

becomes:

```python
len("") == 0
```

So it adds `""` to the answer.

That is why we need this guard clause:

```python
if not digits:
    return []
```

---

## How the Stack DFS Works

For:

```python
digits = "23"
```

Initial state:

```python
stack = [""]
answer = []
```

Pop `""` from stack.

Current length is `0`, so we look at:

```python
digits[0] = "2"
```

Letters for `"2"`:

```python
"abc"
```

Push:

```python
"a", "b", "c"
```

Stack becomes:

```python
["a", "b", "c"]
```

Because stack is **LIFO** — last in, first out — it pops `"c"` first.

Then it looks at:

```python
digits[1] = "3"
```

Letters for `"3"`:

```python
"def"
```

Push:

```python
"cd", "ce", "cf"
```

So the final answer order may be:

```python
["cf", "ce", "cd", "bf", "be", "bd", "af", "ae", "ad"]
```

This is still accepted by LeetCode because the output order does not matter.

---

## Why This Is DFS

A stack naturally gives DFS behavior.

DFS means:

> Go deep into one path first before trying another path.

For example, your stack may process:

```text
c -> cf -> ce -> cd
b -> bf -> be -> bd
a -> af -> ae -> ad
```

This is different from BFS, but both can solve this problem.

---

## Runtime Complexity

Let:

```text
n = len(digits)
```

Each digit maps to at most 4 letters.

For example:

```text
7 -> pqrs
9 -> wxyz
```

So in the worst case, the number of combinations is:

```text
4^n
```

Each combination has length `n`.

Also, this line:

```python
stack.append(current + letter)
```

creates a new string, which can cost up to `O(n)`.

Therefore, the total runtime complexity is:

```text
O(n * 4^n)
```

---

## Space Complexity

The final answer stores all combinations.

There are up to:

```text
4^n
```

combinations, and each has length `n`.

So the output space is:

```text
O(n * 4^n)
```

The stack can also contain many partial strings, so practical auxiliary space can also grow significantly.

Overall space complexity:

```text
O(n * 4^n)
```

---

## Key Takeaways

- This problem is a classic DFS / backtracking problem.
- Your stack solution is valid and clean.
- The only necessary fix is handling `digits = ""`.
- Stack solution = iterative DFS.
- Recursive solution = recursive DFS / backtracking.
- Time complexity is `O(n * 4^n)`.
- Space complexity is `O(n * 4^n)` because we store all answers.

