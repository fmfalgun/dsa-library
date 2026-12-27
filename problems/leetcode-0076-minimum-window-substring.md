---
slug: leetcode-0076-minimum-window-substring
kind: problem
title: "Minimum Window Substring"
summary: "Shortest part of a text that contains all letters of a pattern, counting repeats."
source: leetcode
source_id: "76"
url: https://leetcode.com/problems/minimum-window-substring/
difficulty: Hard
uses: [sliding-window, hash-table]
similar: [leetcode-0003-longest-substring-without-repeating-characters]
languages: [python]
tags: [strings, sliding-window, hashing]
status: unsolved
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Problem in my own words

Find the shortest run of neighbouring characters in a text that includes every character of a second string as often as it occurs there. Return the empty string if there is none.

## Constraints

Both strings have up to about 10^5 characters. Check the judge page for the exact limits.

## Key observation

If a window is good, all larger windows around it are good too, so only shrinking can improve it. If it is bad, only extending can help. So both ends move only forwards.

## Approaches

### Brute force

Test every substring against the needed counts. O(n^2) windows or more work.

### Optimal: sliding window with counts

Keep how many of each character are still missing and one total. Extend until nothing is missing, then shrink while the window stays good. O(n + m) time.

## Solution

```python
from collections import Counter


def min_window(text: str, required: str) -> str:
    """Return the shortest substring of text that covers required, or ''."""
    missing = Counter(required)
    total_missing = len(required)
    start = 0
    best = ""
    for end, character in enumerate(text, start=1):
        total_missing -= missing[character] > 0
        missing[character] -= 1
        while total_missing == 0 and start < end:
            if not best or end - start < len(best):
                best = text[start:end]
            missing[text[start]] += 1
            total_missing += missing[text[start]] > 0
            start += 1
    return best


assert min_window("ADOBECODEBANC", "ABC") == "BANC"
assert min_window("a", "aa") == ""
assert min_window("aab", "ab") == "ab"
```

## Edge cases and pitfalls

- Counts matter: `aa` is not covered by a single `a`.
- A count below zero means that the window has more than needed.
- Only lower the total for characters that were really missing.

## What this problem teaches

The shrinking kind of `sliding-window`: extend until valid, then shrink while valid. One total avoids comparing whole tables in every step.
