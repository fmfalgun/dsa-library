---
slug: leetcode-0001-two-sum
kind: problem
title: "Two Sum"
summary: "Find the positions of two numbers in an array that add up to a target."
source: leetcode
source_id: "1"
url: https://leetcode.com/problems/two-sum/
difficulty: Easy
uses: [hash-table]
languages: [python]
tags: [arrays, hashing]
status: unsolved
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Problem in my own words

Given unsorted integers and a target, return the positions of the two different items whose sum is the target. Exactly one answer exists.

## Constraints

Up to about 10^4 numbers, which may be negative. Check the judge page for the exact limits.

## Key observation

While reading a number, its partner is already known: it is `target - number`. So the only question is whether that partner was seen before, and a hash table answers it in O(1).

## Approaches

### Brute force

Try every pair. O(n^2) time, O(1) extra space.

### Optimal: hash table

Go through the array once and remember the position of every value. Look up the partner before storing the current value. O(n) time on average, O(n) space.

## Solution

```python
def two_sum(numbers: list[int], target: int) -> list[int]:
    """Return the positions of the two numbers that add up to target."""
    position_of: dict[int, int] = {}
    for position, number in enumerate(numbers):
        partner = target - number
        if partner in position_of:
            return [position_of[partner], position]
        position_of[number] = position
    raise ValueError("no two numbers add up to the target")


assert two_sum([2, 7, 11, 15], 9) == [0, 1]
assert two_sum([3, 3], 6) == [0, 1]
assert two_sum([3, 2, 4], 6) == [1, 2]
```

## Edge cases and pitfalls

- Look up first and store second, or a number could be paired with itself.
- The same value can appear twice, as in `[3, 3]` with target 6.
- Sorting first loses the original positions.

## What this problem teaches

Trading memory for time: a `hash-table` turns "search for a partner" from O(n) into O(1). If the array were sorted, `two-pointers` would need no extra memory.
