---
slug: kmp
kind: concept
title: Knuth-Morris-Pratt algorithm
summary: Finds a pattern in a text in O(n + m) by using the pattern's own repeated beginnings to never re-read the text.
type: algorithm
aliases: [knuth-morris-pratt, prefix function, failure function]
complexity:
  build-table: {time: "O(m)", space: "O(m)"}
  search: {time: "O(n)", space: "O(m)"}
prerequisites: [arrays, amortized-analysis]
tags: [strings, searching]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

You look for `ABABC` and have matched `ABAB`, but the next letter is wrong. The simple method starts again one position later. But you already know that the text just showed `ABAB`, whose end `AB` is also the start of the pattern. So continue with two letters already matched.

## How it works

**Prefix function.** `border[i]` is the length of the longest proper prefix of the pattern's first i + 1 characters that is also a suffix of them. Proper means not the whole part.

| i | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| pattern | A | B | A | B | C |
| border | 0 | 0 | 1 | 2 | 0 |

**Search.** Keep `matched`, the number of pattern characters matched so far. For each text character:

1. While it does not match the next pattern character and `matched > 0`, set `matched = border[matched - 1]`.
2. If it matches, add 1 to `matched`.
3. If `matched` is the full length, report a match and continue with `matched = border[matched - 1]`.

Searching for `ABABC` in `ABABABC`:

| Text character | matched after | Note |
| --- | --- | --- |
| A B A B | 4 | |
| A | 3 | expected C; fall back to 2, then A matches |
| B | 4 | |
| C | 5 | found, starting at index 2 |

The table is built the same way, by matching the pattern against itself.

## Operations and complexity

**Why it is linear.** `matched` grows by at most 1 per text character and never goes below 0. Every fallback makes it smaller. So there are at most n fallbacks in total, and at most 2n comparisons.

| Algorithm | Preparation | Search | Note |
| --- | --- | --- | --- |
| simple | none | O(n * m) worst | fast on normal text |
| KMP | O(m) | O(n) | never moves back in the text |
| Rabin-Karp | O(m) | O(n) expected | good for many patterns |
| Z-algorithm | O(n + m) in total | | easier to remember |
| Boyer-Moore | O(m + alphabet) | often less than n | skips ahead; used in practice |

## Implementation

```python
"""Knuth-Morris-Pratt string search."""


def border_lengths(pattern):
    """Return, for each prefix, the length of its longest proper prefix that is also a suffix."""
    borders = [0] * len(pattern)
    matched = 0
    for index in range(1, len(pattern)):
        while matched > 0 and pattern[index] != pattern[matched]:
            matched = borders[matched - 1]
        if pattern[index] == pattern[matched]:
            matched += 1
        borders[index] = matched
    return borders


def find_all(text, pattern):
    """Return the start of every occurrence of a non-empty pattern, including overlaps."""
    if not pattern:
        raise ValueError("pattern must not be empty")
    borders = border_lengths(pattern)
    starts, matched = [], 0
    for index, character in enumerate(text):
        while matched > 0 and character != pattern[matched]:
            matched = borders[matched - 1]
        if character == pattern[matched]:
            matched += 1
        if matched == len(pattern):
            starts.append(index - matched + 1)
            matched = borders[matched - 1]
    return starts


def smallest_period(text):
    """Return the length of the shortest block that repeats to give text exactly."""
    period = len(text) - border_lengths(text)[-1]
    return period if len(text) % period == 0 else len(text)


assert border_lengths("ABABC") == [0, 0, 1, 2, 0]
assert border_lengths("aabaaab") == [0, 1, 0, 1, 2, 2, 3]
assert find_all("ABABABC", "ABABC") == [2]
assert find_all("aaaa", "aa") == [0, 1, 2]
assert smallest_period("abcabcabc") == 3 and smallest_period("abcab") == 5
```

## Variants

- **Automaton**: a table with the next state for every state and character. Exactly one step per character.
- **Aho-Corasick**: KMP on a trie, to find many patterns at once.
- **Shortest palindrome**: the border of `s + "#" + reverse(s)` gives the longest palindrome at the start of s.
- **Counting prefixes**: use the borders to count how often each prefix occurs.

## When to use / signals in a problem

- Exact search where the worst case matters, or the text is a stream that cannot be re-read.
- "Is this string made of a repeated part?"
- Longest prefix that is also a suffix.
- For everyday work, use the built-in search, such as `str.find`.

## Pitfalls

- Falling back to `borders[matched]` instead of `borders[matched - 1]`.
- Using `if` instead of `while` for the fallback. One step may not be enough.
- Setting `matched = 0` after a match, which misses overlapping matches.
- Counting the whole string as its own border.
- Exams sometimes start the table at -1 or use 1-based positions. Check the definition.

## Notes

If b is the longest border of a string of length n, then n - b is its smallest period. If that divides n, the string is a repetition of its first n - b characters.
