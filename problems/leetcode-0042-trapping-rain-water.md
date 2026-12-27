---
slug: leetcode-0042-trapping-rain-water
kind: problem
title: "Trapping Rain Water"
summary: "Total rain water held between bars of different heights."
source: leetcode
source_id: "42"
url: https://leetcode.com/problems/trapping-rain-water/
difficulty: Hard
uses: [two-pointers]
languages: [python]
tags: [arrays, two-pointers]
status: unsolved
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Problem in my own words

Bars of width 1 stand side by side. After rain, water stays between higher bars. Return how many units of water remain.

## Constraints

Up to about 2 * 10^4 bars with heights of 0 or more. Check the judge page for the exact limits.

## Key observation

Above one bar, the water reaches the lower one of two values: the highest bar to its left and the highest bar to its right. If the left maximum is the smaller one, the exact right maximum does not matter, because it can only be higher.

## Approaches

### Brute force

For each bar, scan both sides for the maximum. O(n^2) time. Storing both maximums in arrays gives O(n) time and O(n) space.

### Optimal: two pointers

Move two pointers inwards and keep the highest bar seen on each side. Always handle the side with the lower maximum, because its water level is already certain. O(n) time, O(1) space.

## Solution

```python
def trapped_water(heights: list[int]) -> int:
    """Return the units of water held between the bars."""
    low, high = 0, len(heights) - 1
    highest_left = highest_right = water = 0
    while low <= high:
        if highest_left <= highest_right:
            highest_left = max(highest_left, heights[low])
            water += highest_left - heights[low]
            low += 1
        else:
            highest_right = max(highest_right, heights[high])
            water += highest_right - heights[high]
            high -= 1
    return water


assert trapped_water([0, 1, 0, 2, 1, 0, 1, 3, 2, 1, 2, 1]) == 6
assert trapped_water([4, 2, 0, 3, 2, 5]) == 9
assert trapped_water([1, 2, 3]) == 0 and trapped_water([]) == 0
```

## Edge cases and pitfalls

- Fewer than three bars hold no water.
- Update the maximum before adding water, so that the amount is never negative.
- Slopes that only rise or only fall hold nothing.

## What this problem teaches

`two-pointers` work here because one side is always decided: the smaller of two limits is known before the larger one is.
