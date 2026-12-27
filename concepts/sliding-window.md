---
slug: sliding-window
kind: concept
title: Sliding window
summary: Maintain a contiguous range and update its answer incrementally as the range moves.
type: technique
aliases: [moving window]
prerequisites: [arrays]
related: [two-pointers]
complexity:
  slide-one-step: {time: "O(1) amortized", space: "O(1)"}
tags: [arrays, strings, sliding-window]
status: draft
show_on: [portfolio]
created: 2026-11-18
updated: 2026-12-27
---

## Intuition

When the question is about every contiguous range of some kind, consecutive ranges share almost all their elements. Reuse the previous answer: add the element that enters, remove the one that leaves.

## How it works

Keep `left` and `right` indices and a summary of the elements between them (a sum, a count map, a deque). Extend `right` one step at a time; move `left` forward while the window breaks the condition (variable size) or after every step (fixed size).

## Operations and complexity

Each index moves at most n times, so the whole scan is O(n) time. Space depends on the summary: O(1) for a sum, O(k) for a count map or deque.

## Implementation

```python
"""Sliding windows: fixed size, longest valid, and shortest valid."""

from collections import Counter


def largest_window_sum(values, size):
    """Return the largest sum of size neighbouring values (1 <= size <= len(values))."""
    current = best = sum(values[:size])
    for right in range(size, len(values)):
        current += values[right] - values[right - size]
        best = max(best, current)
    return best


def longest_unique_substring(text):
    """Return the length of the longest part of text without a repeated character."""
    last_seen, left, best = {}, 0, 0
    for right, character in enumerate(text):
        left = max(left, last_seen.get(character, -1) + 1)
        last_seen[character] = right
        best = max(best, right - left + 1)
    return best


def shortest_with_sum(values, target):
    """Return the length of the shortest part with sum >= target > 0, or 0 if there is none.

    The values must not be negative.
    """
    left = current = 0
    best = len(values) + 1
    for right, value in enumerate(values):
        current += value
        while current >= target:
            best = min(best, right - left + 1)
            current -= values[left]
            left += 1
    return best if best <= len(values) else 0


def smallest_covering_window(text, required):
    """Return the shortest part of text holding every character of required, with counts."""
    missing, still_needed = Counter(required), len(required)
    left, best = 0, None
    for right, character in enumerate(text):
        still_needed -= missing[character] > 0
        missing[character] -= 1
        while still_needed == 0:
            if best is None or right - left < best[1] - best[0]:
                best = (left, right)
            missing[text[left]] += 1
            still_needed += missing[text[left]] > 0
            left += 1
    return "" if best is None else text[best[0] : best[1] + 1]


assert largest_window_sum([2, 1, 5, 1, 3, 2], 3) == 9
assert longest_unique_substring("abcabcbb") == 3 and longest_unique_substring("abba") == 2
assert shortest_with_sum([2, 3, 1, 2, 4, 3], 7) == 2 and shortest_with_sum([1, 1], 5) == 0
assert smallest_covering_window("ADOBECODEBANC", "ABC") == "BANC"
```

For a **longest** window, shrink while it is invalid and record after shrinking. For a **shortest** window, shrink while it is valid and record before each step.

## Variants

- Fixed-size window.
- Variable-size window (longest or shortest range satisfying a condition).
- Windows whose summary is not invertible (maximum, minimum): use a `monotonic-deque`.

## When to use / signals in a problem

"Subarray" or "substring", "every window of size k", "longest/shortest range such that...", and all elements non-negative when sums are involved.

## Pitfalls

- Variable windows with negative numbers: shrinking no longer restores validity, so use prefix sums instead.
- Off-by-one when removing `a[i - k]`.

## Notes

Closely related to `two-pointers`: a variable window is two pointers moving the same way.
