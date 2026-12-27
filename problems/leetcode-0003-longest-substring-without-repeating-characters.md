---
slug: leetcode-0003-longest-substring-without-repeating-characters
kind: problem
title: "Longest Substring Without Repeating Characters"
summary: "Length of the longest part of a string in which no character repeats."
source: leetcode
source_id: "3"
url: https://leetcode.com/problems/longest-substring-without-repeating-characters/
difficulty: Medium
uses: [sliding-window, hash-table]
languages: [python]
tags: [strings, sliding-window, hashing]
status: unsolved
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Problem in my own words

Given a string, find the longest run of neighbouring characters that are all different, and return its length.

## Constraints

Up to about 5 * 10^4 characters of any kind. Check the judge page for the exact limits.

## Key observation

If a window has no repeats and the next character was last seen inside it, no window that includes both copies can work. So the start can jump directly past the earlier copy, and it never has to move back.

## Approaches

### Brute force

Check every substring for repeats. O(n^3) time, or O(n^2) when each start is extended until the first repeat.

### Optimal: sliding window

Remember the last position of each character. Move the end one step at a time and jump the start past an earlier copy. O(n) time, O(size of the alphabet) space.

## Solution

```python
def longest_unique_length(text: str) -> int:
    """Return the length of the longest substring without repeated characters."""
    last_position: dict[str, int] = {}
    start = longest = 0
    for end, character in enumerate(text):
        if last_position.get(character, -1) >= start:
            start = last_position[character] + 1
        last_position[character] = end
        longest = max(longest, end - start + 1)
    return longest


assert longest_unique_length("abcabcbb") == 3
assert longest_unique_length("abba") == 2
assert longest_unique_length("") == 0
```

## Edge cases and pitfalls

- `abba`: when the last `a` arrives, its old position lies before the window, so the start must not move back. That is why the check compares with `start`.
- The empty string has answer 0.
- Substring means neighbouring characters; a subsequence could skip some.

## What this problem teaches

A `sliding-window` fits whenever extending a bad window can never repair it.
