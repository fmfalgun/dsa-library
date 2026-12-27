---
slug: leetcode-0128-longest-consecutive-sequence
kind: problem
title: "Longest Consecutive Sequence"
summary: "Length of the longest run of consecutive integers in an unsorted array, in O(n)."
source: leetcode
source_id: "128"
url: https://leetcode.com/problems/longest-consecutive-sequence/
difficulty: Medium
uses: [hash-table]
languages: [python]
tags: [arrays, hashing]
status: unsolved
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Problem in my own words

The numbers may stand anywhere in the array. Find the longest run such as 1, 2, 3, 4 whose members all occur, and return its length.

## Constraints

Up to about 10^5 numbers; O(n) time is required. Check the judge page for the exact limits.

## Key observation

A run is counted once if counting only begins at its first number, which is a number whose predecessor does not occur. A set tells in O(1) whether a number occurs.

## Approaches

### Brute force

For each number, search the array for the next one, and so on. O(n^2) time or worse. Sorting first gives O(n log n).

### Optimal: set and run starts

Put all numbers in a set. For each number without a predecessor, count upwards. Every number is visited at most twice, so O(n) time on average and O(n) space.

## Solution

```python
def longest_run(numbers: list[int]) -> int:
    """Return the length of the longest run of consecutive integers."""
    present = set(numbers)
    longest = 0
    for number in present:
        if number - 1 in present:
            continue  # not the first number of its run
        end = number + 1
        while end in present:
            end += 1
        longest = max(longest, end - number)
    return longest


assert longest_run([100, 4, 200, 1, 3, 2]) == 4
assert longest_run([1, 2, 2, 3]) == 3
assert longest_run([]) == 0
```

## Edge cases and pitfalls

- Without the check for the predecessor, the time grows to O(n^2) for one long run.
- Loop over the set, not the array, so that repeated run starts are not counted again.
- An empty array has answer 0.

## What this problem teaches

A nested loop is not always O(n^2). Count how often the inner step runs in total, as in `amortized-analysis`.
