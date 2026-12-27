---
slug: leetcode-0020-valid-parentheses
kind: problem
title: "Valid Parentheses"
summary: "Check whether every bracket in a string is closed by the right kind in the right order."
source: leetcode
source_id: "20"
url: https://leetcode.com/problems/valid-parentheses/
difficulty: Easy
uses: [stack]
languages: [python]
tags: [strings, stacks-queues]
status: unsolved
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Problem in my own words

The string contains only the six bracket characters. It is valid if each opening bracket is closed by the same kind and pairs never cross.

## Constraints

Up to about 10^4 characters. Check the judge page for the exact limits.

## Key observation

The next closing bracket must match the most recent opening bracket that is still open. "Most recent first" is exactly what a stack gives.

## Approaches

### Brute force

Remove neighbouring pairs such as `()` again and again until nothing changes. O(n^2) time.

### Optimal: stack

Push opening brackets. At a closing bracket, pop and compare. The string is valid if nothing is left at the end. O(n) time, O(n) space.

## Solution

```python
OPENING_FOR = {")": "(", "]": "[", "}": "{"}


def is_valid(text: str) -> bool:
    """Return whether all brackets are closed correctly."""
    waiting: list[str] = []
    for bracket in text:
        if bracket not in OPENING_FOR:
            waiting.append(bracket)
        elif not waiting or waiting.pop() != OPENING_FOR[bracket]:
            return False
    return not waiting


assert is_valid("([]{})")
assert not is_valid("([)]")
assert not is_valid(")") and not is_valid("((")
```

## Edge cases and pitfalls

- A closing bracket with an empty stack, as in `)`, must not crash.
- Leftover opening brackets, as in `((`, make it invalid.
- Counting the kinds is not enough: `([)]` has equal counts but crosses.

## What this problem teaches

Nested structures call for a `stack`: the last thing opened is the first thing closed.
