---
slug: leetcode-0056-merge-intervals
kind: problem
title: "Merge Intervals"
summary: "Merge all overlapping intervals into the fewest separate ones."
source: leetcode
source_id: "56"
url: https://leetcode.com/problems/merge-intervals/
difficulty: Medium
uses: [activity-selection, greedy]
languages: [python]
tags: [intervals, sorting]
status: unsolved
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Problem in my own words

Given intervals as start and end, join all that overlap or touch, and return the separate intervals that cover the same range.

## Constraints

Up to about 10^4 intervals. Check the judge page for the exact limits.

## Key observation

After sorting by start, an interval can only overlap the last merged one. If it starts after that one ends, so do all later intervals.

## Approaches

### Brute force

Join any two overlapping intervals and repeat until nothing changes. O(n^2) time or worse.

### Optimal: sort by start

Sort, then either extend the last merged interval or begin a new one. O(n log n) time, O(n) space for the result.

## Solution

```python
def merge_intervals(intervals: list[list[int]]) -> list[list[int]]:
    """Return the separate intervals that cover the same range."""
    merged: list[list[int]] = []
    for start, end in sorted(intervals):
        if merged and start <= merged[-1][1]:
            merged[-1][1] = max(merged[-1][1], end)
        else:
            merged.append([start, end])
    return merged


assert merge_intervals([[8, 10], [1, 3], [2, 6], [15, 18]]) == [[1, 6], [8, 10], [15, 18]]
assert merge_intervals([[1, 4], [4, 5]]) == [[1, 5]]
assert merge_intervals([[1, 9], [2, 3]]) == [[1, 9]]
```

## Edge cases and pitfalls

- An interval can lie completely inside the last one, so take the maximum of both ends.
- Touching intervals such as `[1, 4]` and `[4, 5]` count as overlapping.
- The input may be unsorted.

## What this problem teaches

For interval problems, sort first. Merging sorts by start, while `activity-selection` sorts by end.
