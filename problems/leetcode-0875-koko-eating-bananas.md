---
slug: leetcode-0875-koko-eating-bananas
kind: problem
title: "Koko Eating Bananas"
summary: "Smallest eating speed that finishes all piles within a number of hours."
source: leetcode
source_id: "875"
url: https://leetcode.com/problems/koko-eating-bananas/
difficulty: Medium
uses: [binary-search]
similar: [leetcode-0033-search-in-rotated-sorted-array]
languages: [python]
tags: [binary-search, arrays]
status: unsolved
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Problem in my own words

Each hour, Koko picks one pile and eats up to `speed` bananas from it, and does not start another pile in that hour. Find the smallest speed that empties all piles in the given hours.

## Constraints

Up to about 10^4 piles of up to about 10^9 bananas; there are at least as many hours as piles. Check the judge page for the exact limits.

## Key observation

If a speed is fast enough, every higher speed is too. So the speeds split into "too slow" and "fast enough", and binary search finds the border.

## Approaches

### Brute force

Try the speeds 1, 2, 3 and so on. O(largest pile * n) time.

### Optimal: binary search on the answer

Search between 1 and the largest pile, and compute the hours needed for the middle speed. O(n log(largest pile)) time, O(1) space.

## Solution

```python
def slowest_speed(piles: list[int], hours: int) -> int:
    """Return the smallest speed that empties all piles in time."""
    low, high = 1, max(piles)
    while low < high:
        speed = (low + high) // 2
        needed = sum((pile + speed - 1) // speed for pile in piles)
        if needed <= hours:
            high = speed
        else:
            low = speed + 1
    return low


assert slowest_speed([3, 6, 7, 11], 8) == 4
assert slowest_speed([30, 11, 23, 4, 20], 5) == 30
assert slowest_speed([1_000_000_000], 2) == 500_000_000
```

## Edge cases and pitfalls

- Round the hours of each pile up: 7 bananas at speed 3 take 3 hours.
- Round with whole numbers, because floating-point division can be wrong for large values.
- Keep the middle when it works (`high = middle`), because it may be the answer.

## What this problem teaches

`binary-search` on the answer: if a yes-or-no test changes only once, search for the point where it changes.
