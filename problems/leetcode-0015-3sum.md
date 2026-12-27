---
slug: leetcode-0015-3sum
kind: problem
title: "3Sum"
summary: "Find all different triples in an array that add up to zero."
source: leetcode
source_id: "15"
url: https://leetcode.com/problems/3sum/
difficulty: Medium
uses: [two-pointers]
similar: [leetcode-0001-two-sum]
languages: [python]
tags: [arrays, two-pointers, sorting]
status: unsolved
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Problem in my own words

Given integers, return every combination of three items with sum 0. The same three values may be reported only once, even if they occur at several positions.

## Constraints

Up to about 3000 numbers, so O(n^2) is fine and O(n^3) is not. Check the judge page for the exact limits.

## Key observation

After sorting, fix the smallest number. The other two must add up to a known value, and in a sorted array two pointers find such pairs in O(n). Sorting also puts equal values next to each other, so repeats are easy to skip.

## Approaches

### Brute force

Try all triples and remove repeats with a set. O(n^3) time.

### Optimal: sort and two pointers

For each first number, move two pointers towards each other. Skip a first number equal to the previous one, and skip equal values after a hit. O(n^2) time, O(1) extra space apart from sorting.

## Solution

```python
def three_sum(numbers: list[int]) -> list[list[int]]:
    """Return all different triples with sum zero."""
    ordered = sorted(numbers)
    triples = []
    for index, first in enumerate(ordered):
        if first > 0:
            break
        if index > 0 and first == ordered[index - 1]:
            continue  # this first number was handled already
        triples += [[first, *pair] for pair in pairs_with_sum(ordered, index + 1, -first)]
    return triples


def pairs_with_sum(ordered: list[int], low: int, target: int) -> list[list[int]]:
    """Return the different pairs in ordered[low:] that add up to target."""
    high = len(ordered) - 1
    pairs: list[list[int]] = []
    while low < high:
        total = ordered[low] + ordered[high]
        if total == target and (not pairs or pairs[-1][0] != ordered[low]):
            pairs.append([ordered[low], ordered[high]])
        if total <= target:
            low += 1
        else:
            high -= 1
    return pairs


assert three_sum([-1, 0, 1, 2, -1, -4]) == [[-1, -1, 2], [-1, 0, 1]]
assert three_sum([0, 0, 0, 0]) == [[0, 0, 0]]
assert three_sum([1, 2]) == []
```

## Edge cases and pitfalls

- Skip repeats of the first number by comparing with the previous one, not the next one, or `[-1, -1, 2]` is lost.
- `[0, 0, 0, 0]` has one answer.
- Once the first number is positive, no answer can follow.

## What this problem teaches

Fixing one item reduces a problem to a smaller one that is already solved, here two-sum on sorted data with `two-pointers`.
