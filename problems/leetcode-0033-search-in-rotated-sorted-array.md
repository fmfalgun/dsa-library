---
slug: leetcode-0033-search-in-rotated-sorted-array
kind: problem
title: "Search in Rotated Sorted Array"
summary: "Find a value in O(log n) in a sorted array that was rotated by an unknown amount."
source: leetcode
source_id: "33"
url: https://leetcode.com/problems/search-in-rotated-sorted-array/
difficulty: Medium
uses: [binary-search]
languages: [python]
tags: [arrays, binary-search]
status: unsolved
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Problem in my own words

A sorted array of different numbers was cut at some point and the two parts were swapped, as in `[4, 5, 6, 0, 1, 2]`. Return the position of a target, or -1.

## Constraints

Up to about 5000 different numbers; O(log n) time is required. Check the judge page for the exact limits.

## Key observation

Cut the current range in the middle. The break can lie in only one half, so at least one half is sorted. For a sorted half, two comparisons tell whether the target lies in it.

## Approaches

### Brute force

Check every item. O(n) time.

### Optimal: binary search on the sorted half

Find out which half is sorted, test whether the target is inside its limits, and keep the right half. O(log n) time, O(1) space.

## Solution

```python
def search(numbers: list[int], target: int) -> int:
    """Return the position of target in a rotated sorted array, or -1."""
    low, high = 0, len(numbers) - 1
    while low <= high:
        middle = (low + high) // 2
        if numbers[middle] == target:
            return middle
        if numbers[low] <= numbers[middle]:  # the left half is sorted
            in_left = numbers[low] <= target < numbers[middle]
        else:  # the right half is sorted
            in_left = not numbers[middle] < target <= numbers[high]
        if in_left:
            high = middle - 1
        else:
            low = middle + 1
    return -1


rotated = [4, 5, 6, 7, 0, 1, 2]
assert [search(rotated, value) for value in rotated] == list(range(7))
assert search(rotated, 3) == -1
assert search([3, 1], 1) == 1 and search([], 5) == -1
```

## Edge cases and pitfalls

- Use `<=` when testing whether the left half is sorted: with two items, low and middle are the same position.
- An array that is not rotated must work too.
- With repeated values this test can fail, and the worst case becomes O(n).

## What this problem teaches

`binary-search` does not need a fully sorted array. It needs a test that safely rules out one half.
