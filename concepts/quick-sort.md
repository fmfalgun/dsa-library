---
slug: quick-sort
kind: concept
title: Quick sort
summary: Partitions items around a pivot and sorts each side recursively; O(n log n) on average with small constants.
type: algorithm
aliases: [quicksort, partition-exchange sort]
complexity:
  best: {time: "O(n log n)", space: "O(log n)"}
  average: {time: "O(n log n)", space: "O(log n)"}
  worst: {time: "O(n^2)", space: "O(log n)"}
prerequisites: [divide-and-conquer]
related: [merge-sort]
tags: [sorting, divide-and-conquer, recursion]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

To line people up by height, pick one person. Everyone shorter stands to the left and everyone taller to the right. That person is now in the final place. Repeat with each side.

## How it works

**Partition** does the real work: choose a pivot and rearrange so that smaller items come before it and larger ones after. Nothing needs combining afterwards.

**Lomuto partition** uses the last item as the pivot. `boundary` marks where the next smaller item goes. Partitioning `[7, 2, 9, 4, 5]` with pivot 5:

| Item read | Action | Array | boundary |
| --- | --- | --- | --- |
| 7 | not smaller | 7 2 9 4 5 | 0 |
| 2 | swap with index 0 | 2 7 9 4 5 | 1 |
| 9 | not smaller | 2 7 9 4 5 | 1 |
| 4 | swap with index 1 | 2 4 9 7 5 | 2 |
| end | swap pivot with index 2 | 2 4 5 7 9 | 2 |

**Hoare partition** moves two indexes inwards and swaps pairs that are on the wrong sides. It makes about three times fewer swaps on random data.

**Three-way partition** makes three groups: smaller, equal, larger. It is the right choice when there are many duplicates, because the equal group is finished at once.

## Operations and complexity

| Case | When | Time |
| --- | --- | --- |
| best | pivot is always the median | O(n log n) |
| average | random order or random pivot | O(n log n), about 1.39 n log2 n comparisons |
| worst | pivot is always the smallest or largest | O(n^2) |

Even a constant split such as 90 to 10 at every level gives O(n log n), only with a deeper tree.

The stack uses O(log n) if you recurse into the smaller side and loop over the larger one. Without this, the worst case is O(n).

Stable: no. In place: yes.

## Implementation

```python
"""Quick sort with a random pivot and three-way partitioning."""

import random


def partition_three_way(values, low, high):
    """Partition values[low..high] around a random pivot.

    Return (first, last), the range now holding the items equal to the pivot.
    """
    pivot = values[random.randint(low, high)]
    smaller_end, index, larger_start = low, low, high
    while index <= larger_start:
        if values[index] < pivot:
            values[smaller_end], values[index] = values[index], values[smaller_end]
            smaller_end += 1
            index += 1
        elif values[index] > pivot:
            values[index], values[larger_start] = values[larger_start], values[index]
            larger_start -= 1  # the item swapped in has not been checked yet
        else:
            index += 1
    return smaller_end, larger_start


def quick_sort(values, low=0, high=None):
    """Sort values[low..high] in place; by default the whole list."""
    if high is None:
        high = len(values) - 1
    while low < high:
        first, last = partition_three_way(values, low, high)
        if first - low < high - last:  # recurse into the smaller side only
            quick_sort(values, low, first - 1)
            low = last + 1
        else:
            quick_sort(values, last + 1, high)
            high = first - 1


for sample in ([7, 2, 9, 4, 5], [], [1], [3, 3, 3, 3], list(range(5000)), [2, 1] * 500):
    expected = sorted(sample)
    quick_sort(sample)
    assert sample == expected
```

## Variants

- **Median of three**: the pivot is the median of the first, middle and last items. Handles sorted input well.
- **Introsort**: switches to heap sort when the recursion gets too deep, so the worst case is O(n log n). Commonly used for `std::sort` in C++.
- **Dual-pivot**: two pivots and three parts. Used by Java for primitive arrays.
- **Quickselect**: follows only one side to find the k-th smallest in O(n) on average.

## When to use / signals in a problem

- General sorting in memory when stability is not needed.
- "Partition", "k-th smallest", or the Dutch national flag problem (sorting only 0s, 1s and 2s).
- Avoid the simple version when an attacker can choose the input.

## Pitfalls

- First or last item as pivot on sorted input gives O(n^2).
- Two-way partitioning with many equal items is also O(n^2) with Lomuto.
- In the three-way version, advancing `index` after swapping with the right side skips an unchecked item.
- With Hoare partition, the pivot is not necessarily in its final place, so the recursive ranges are different from Lomuto's.
- Expecting stability.

## Notes

For exams: in the worst case the recurrence is T(n) = T(n - 1) + O(n) = O(n^2). If the pivot is always the exact median, found in O(n), the recurrence is T(n) = 2T(n/2) + O(n) = O(n log n), even in the worst case.
