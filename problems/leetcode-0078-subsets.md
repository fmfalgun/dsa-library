---
slug: leetcode-0078-subsets
kind: problem
title: "Subsets"
summary: "List every subset of a set of different numbers."
source: leetcode
source_id: "78"
url: https://leetcode.com/problems/subsets/
difficulty: Medium
uses: [backtracking, bit-manipulation]
languages: [python]
tags: [backtracking, combinatorics]
status: unsolved
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Problem in my own words

Given different integers, return all possible selections, from the empty one to the full set, each exactly once.

## Constraints

At most about 10 numbers, because there are 2^n subsets. Check the judge page for the exact limits.

## Key observation

Every number is either in or out, which gives 2^n subsets. To avoid repeats, only add numbers that come after the last chosen one.

## Approaches

### Brute force

Build all ordered selections and remove repeats. This does far more work than the 2^n answers need.

### Optimal: backtracking

Record the current selection, then add each later number in turn, recurse and take it out again. O(n * 2^n) time, which is the size of the output. Alternatively count from 0 to 2^n - 1 and read the bits.

## Solution

```python
def subsets(numbers: list[int]) -> list[list[int]]:
    """Return all subsets of different numbers."""
    found: list[list[int]] = []
    chosen: list[int] = []

    def extend(start: int) -> None:
        """Record the chosen numbers and all ways to add later ones."""
        found.append(chosen.copy())
        for index in range(start, len(numbers)):
            chosen.append(numbers[index])
            extend(index + 1)
            chosen.pop()

    extend(0)
    return found


assert subsets([1, 2, 3]) == [[], [1], [1, 2], [1, 2, 3], [1, 3], [2], [2, 3], [3]]
assert subsets([]) == [[]]
```

## Edge cases and pitfalls

- The empty set is a subset.
- Store a copy of the selection, or all answers change together.
- With repeated numbers, sort first and skip equal neighbours at the same level.

## What this problem teaches

The basic pattern of `backtracking`: choose, explore, undo. `bit-manipulation` gives the same list without recursion.
