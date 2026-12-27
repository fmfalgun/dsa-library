---
slug: leetcode-1143-longest-common-subsequence
kind: problem
title: "Longest Common Subsequence"
summary: "Length of the longest sequence of characters that occurs in order in two strings."
source: leetcode
source_id: "1143"
url: https://leetcode.com/problems/longest-common-subsequence/
difficulty: Medium
uses: [longest-common-subsequence, dynamic-programming]
languages: [python]
tags: [strings, dynamic-programming]
status: unsolved
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Problem in my own words

A subsequence keeps the order of characters but may skip some. Return the length of the longest subsequence that two strings share, or 0.

## Constraints

Both strings have up to about 1000 characters. Check the judge page for the exact limits.

## Key observation

Look at the last characters. If they are equal, they can be matched and both strings get shorter. If not, at least one of them is not needed, so drop one or the other and take the better result.

## Approaches

### Brute force

Test every subsequence of the first string. O(2^n * m) time.

### Optimal: table of prefixes

Entry (i, j) holds the answer for the first i and the first j characters. O(n * m) time. Two rows are enough, so O(m) space.

## Solution

```python
def common_length(first: str, second: str) -> int:
    """Return the length of the longest common subsequence."""
    previous = [0] * (len(second) + 1)
    for letter in first:
        current = [0]
        for column, other in enumerate(second):
            if letter == other:
                current.append(previous[column] + 1)
            else:
                current.append(max(previous[column + 1], current[column]))
        previous = current
    return previous[-1]


assert common_length("abcde", "ace") == 3
assert common_length("abc", "def") == 0
assert common_length("", "abc") == 0
```

## Edge cases and pitfalls

- A subsequence is not a substring: the characters need not be neighbours.
- An extra row and column of zeros stand for the empty string and avoid special cases.
- To rebuild the subsequence itself, keep the whole table.

## What this problem teaches

The model for `dynamic-programming` on two strings. `edit-distance` and the `diff` tool use the same table.
