---
slug: z-algorithm
kind: concept
title: Z-algorithm
summary: Computes, for every position, how long the text from there matches the beginning of the string, in O(n) total.
type: algorithm
aliases: [z-function, z-array]
complexity:
  build: {time: "O(n)", space: "O(n)"}
  pattern-search: {time: "O(n + m)", space: "O(n + m)"}
prerequisites: [arrays, two-pointers]
related: [kmp, rabin-karp]
tags: [strings, searching]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

At every position, ask: how many characters from here are the same as at the start of the string? Counting each time from zero is slow. But if you already know that a stretch of text equals the beginning, you can copy answers from the beginning.

## How it works

`z[i]` is the length of the longest common prefix of the string and its part starting at i. By convention `z[0]` is set to the full length or 0. Here it is the length.

| i | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| string | a | a | b | c | a | a | b |
| z | 7 | 1 | 0 | 0 | 3 | 1 | 0 |

At position 4, `aab` matches the beginning `aab`, so z is 3.

**The window.** Keep the match `[left, right)` that reaches furthest to the right. Its text equals the beginning of the string. For a new position i:

1. If i is inside the window, position `i - left` at the beginning has the same surroundings. Start with `min(right - i, z[i - left])`.
2. Extend by comparing characters one by one.
3. If the match goes past `right`, it becomes the new window.

In the example, at i = 5 the window is [4, 7). Then `z[5 - 4] = z[1] = 1`, and `right - i = 2`. The value 1 is copied, and the next comparison (b with a) fails at once.

**Pattern search.** Build `pattern + separator + text`, where the separator appears in neither. Every position with z equal to the pattern's length is a match.

## Operations and complexity

Every successful comparison moves `right` forward, and it can move at most n times. Each position has at most one failed comparison. So the total is O(n).

| | Z-algorithm | KMP |
| --- | --- | --- |
| tells you | match length starting here | border length ending here |
| pattern search | O(n + m) | O(n + m) |
| memory for a search | O(n + m), or O(m) with care | O(m) |
| text as a stream | needs changes | natural |

## Implementation

```python
"""Z-algorithm and two of its uses."""


def z_array(text):
    """Return, for each position, the length of the match with the start of text."""
    lengths = [0] * len(text)
    if text:
        lengths[0] = len(text)
    left = right = 0
    for index in range(1, len(text)):
        if index < right:
            lengths[index] = min(right - index, lengths[index - left])
        while index + lengths[index] < len(text) and text[lengths[index]] == text[index + lengths[index]]:
            lengths[index] += 1
        if index + lengths[index] > right:
            left, right = index, index + lengths[index]
    return lengths


def find_all(text, pattern, separator="\0"):
    """Return the start of every occurrence; separator must appear in neither string."""
    lengths = z_array(pattern + separator + text)
    offset = len(pattern) + len(separator)
    return [index - offset for index in range(offset, len(lengths)) if lengths[index] == len(pattern)]


def smallest_period(text):
    """Return the length of the shortest block that repeats to give text exactly."""
    lengths = z_array(text)
    return next(
        (size for size in range(1, len(text)) if len(text) % size == 0 and size + lengths[size] == len(text)),
        len(text),
    )


assert z_array("aabcaab") == [7, 1, 0, 0, 3, 1, 0]
assert z_array("aaaa") == [4, 3, 2, 1] and z_array("") == []
assert find_all("abracadabra", "abra") == [0, 7]
assert smallest_period("ababab") == 2 and smallest_period("abcab") == 5
```

## Variants

- **On the reversed string**: gives matches with the end, for finding patterns with one wrong character.
- **Number of different substrings**: add characters one at a time, O(n^2) in total.
- **Manacher's algorithm**: uses the same window idea to find all palindromes in O(n).

## When to use / signals in a problem

- Searching for a pattern, when you want code that is short and easy to check.
- Comparing the beginning of a string with all its later parts.
- Periods and repeated blocks.
- Works on lists of numbers too.

## Pitfalls

- Forgetting the limit `right - index`. Beyond the window nothing is known yet.
- A separator that also appears in the text.
- Different conventions for `z[0]`.
- Updating the window even when the new match does not reach further right.

## Notes

The Z-array and the prefix function of KMP hold the same information, and each can be computed from the other in O(n). Choose the one whose meaning fits the question better.
