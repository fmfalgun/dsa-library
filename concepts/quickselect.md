---
slug: quickselect
kind: concept
title: Quickselect
summary: Finds the k-th smallest item by partitioning like quick sort but following only one side; O(n) on average.
type: algorithm
aliases: [selection algorithm, hoare's selection algorithm]
complexity:
  best: {time: "O(n)", space: "O(1)"}
  average: {time: "O(n)", space: "O(1)"}
  worst: {time: "O(n^2)", space: "O(1)"}
prerequisites: [quick-sort]
related: [heap]
tags: [searching, divide-and-conquer]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

To find the 10th tallest person, you do not need everyone in order. Pick someone and split the group into shorter and taller. Counting one side tells you which group holds the answer, and you can send the other group home.

## How it works

1. Partition around a pivot. The pivot lands at its final sorted position p.
2. If p is the position you want, return it.
3. Otherwise continue only in the side that contains the position.

Finding the 3rd smallest of `[7, 2, 9, 4, 5]` means sorted position 2 (0-based). With pivot 5 the array becomes `[2, 4, 5, 7, 9]` and the pivot is at position 2, so the answer is 5.

## Operations and complexity

With good pivots the ranges shrink by a constant factor: n + n/2 + n/4 + ... < 2n, so O(n). With the worst pivots they shrink by one each time: O(n^2).

| Method for the k-th smallest | Time | Extra space | Note |
| --- | --- | --- | --- |
| sort, then index | O(n log n) | depends on the sort | simplest |
| heap of size k | O(n log k) | O(k) | works on a stream |
| quickselect | O(n) average | O(1) | changes the array order |
| median of medians | O(n) worst case | O(log n) | slower in practice |

## Implementation

```python
"""Quickselect with a random pivot."""

import random


def partition(values, low, high):
    """Partition values[low..high] around a random pivot; return the pivot's position."""
    chosen = random.randint(low, high)
    values[chosen], values[high] = values[high], values[chosen]
    boundary = low
    for index in range(low, high):
        if values[index] < values[high]:
            values[index], values[boundary] = values[boundary], values[index]
            boundary += 1
    values[boundary], values[high] = values[high], values[boundary]
    return boundary


def kth_smallest(values, rank):
    """Return the rank-th smallest value (rank 1 is the minimum) without changing values."""
    if not 1 <= rank <= len(values):
        raise ValueError("rank must be between 1 and the number of values")
    remaining = list(values)
    low, high, target = 0, len(remaining) - 1, rank - 1
    while True:
        position = partition(remaining, low, high)
        if position == target:
            return remaining[position]
        if position < target:
            low = position + 1
        else:
            high = position - 1


numbers = [7, 2, 9, 4, 5]
assert [kth_smallest(numbers, rank) for rank in range(1, 6)] == [2, 4, 5, 7, 9]
assert kth_smallest([3, 1, 3, 3], 2) == 3
```

The copy costs O(n) space. Work directly on the input if changing it is allowed.

## Variants

- **Median of medians**: groups of 5, take each group's median, and use the median of those as pivot. At least about 30% of items are removed each round, which gives O(n) in the worst case: T(n) <= T(n/5) + T(7n/10) + O(n).
- **Introselect**: quickselect with a safe fallback. Commonly used for `std::nth_element` in C++.
- **Three-way partition**: better with many duplicates.
- **k-th largest**: the same as the (n - k + 1)-th smallest.

## When to use / signals in a problem

- "k-th largest", "median", or "top k in any order" on data that fits in memory.
- Use a heap instead when data arrives as a stream or k is small.

## Pitfalls

- Mixing 1-based rank with 0-based index.
- Adjusting k when moving to the right side. If you keep absolute positions, as above, do not subtract anything.
- Many equal items make the two-way partition O(n^2).
- After it finishes, the first k items are the k smallest, but they are not sorted.

## Notes

Finding both the minimum and maximum needs only ceil(3n/2) - 2 comparisons: compare items in pairs, then the smaller with the minimum and the larger with the maximum. Finding the second smallest needs n + ceil(log2 n) - 2, using a tournament.
