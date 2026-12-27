---
slug: leetcode-0139-word-break
kind: problem
title: "Word Break"
summary: "Check whether a string can be cut into words from a dictionary."
source: leetcode
source_id: "139"
url: https://leetcode.com/problems/word-break/
difficulty: Medium
uses: [dynamic-programming, hash-table]
languages: [python]
tags: [strings, dynamic-programming]
status: unsolved
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Problem in my own words

Given a string and a list of words, decide whether the string can be written as words from the list, one after another. Words may be used several times.

## Constraints

Up to about 300 characters and about 1000 words of up to about 20 letters. Check the judge page for the exact limits.

## Key observation

The first `end` characters can be cut into words if a word ends there and the part before that word can be cut as well. So the answer depends only on shorter prefixes.

## Approaches

### Brute force

Try every first word and recurse on the rest. O(2^n) time, because the same rest is tried many times.

### Optimal: dynamic programming over prefixes

Store for each prefix length whether it can be cut. Test each word at each end. O(n * total length of the words) time, O(n) space.

## Solution

```python
def can_break(text: str, words: list[str]) -> bool:
    """Return whether text is a sequence of the given words."""
    possible = [True] + [False] * len(text)
    for end in range(1, len(text) + 1):
        possible[end] = any(
            len(word) <= end and possible[end - len(word)] and text.startswith(word, end - len(word))
            for word in words
        )
    return possible[-1]


assert can_break("leetcode", ["leet", "code"])
assert can_break("aaaaaaa", ["aaaa", "aaa"])
assert not can_break("catsandog", ["cats", "dog", "sand", "and", "cat"])
```

## Edge cases and pitfalls

- The empty prefix counts as possible; it is the base case.
- Always taking the longest word fails: `aaaaaaa` with `aaaa` and `aaa` needs one of each.
- All characters must be used.

## What this problem teaches

`dynamic-programming` on prefixes: when choices lead to the same remaining text, solve each remaining text once.
