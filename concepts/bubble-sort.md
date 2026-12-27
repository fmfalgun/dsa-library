---
slug: bubble-sort
kind: concept
title: Bubble sort
summary: Repeatedly swaps neighbours that are in the wrong order, so the largest remaining item moves to the end each pass.
type: algorithm
aliases: [sinking sort]
complexity:
  best: {time: "O(n)", space: "O(1)"}
  average: {time: "O(n^2)", space: "O(1)"}
  worst: {time: "O(n^2)", space: "O(1)"}
prerequisites: [arrays, complexity-analysis]
tags: [sorting]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

People in a line compare heights with the person next to them and swap if the taller one is in front. After one walk along the line, the tallest person is at the end.

## How it works

Pass over the array, comparing each pair of neighbours and swapping when the left one is larger. After pass k, the k largest items are in their final places, so each pass can stop earlier. If a pass makes no swap, the array is sorted.

Sorting `[5, 1, 4, 2]`:

| Pass | Array after the pass | Swaps |
| --- | --- | --- |
| 1 | 1 4 2 5 | 3 |
| 2 | 1 2 4 5 | 1 |
| 3 | 1 2 4 5 | 0, so stop |

## Operations and complexity

| Case | Comparisons | Swaps |
| --- | --- | --- |
| best: already sorted, with early exit | n - 1 | 0 |
| average | about n^2/2 | n(n - 1)/4 |
| worst: reversed | n(n - 1)/2 | n(n - 1)/2 |

Each swap of neighbours removes exactly one **inversion** (a pair in the wrong order). So the number of swaps equals the number of inversions.

Stable: yes. In place: yes. Adaptive: yes, with the early exit.

## Implementation

```python
"""Bubble sort with early exit."""


def bubble_sort(values):
    """Sort values in place and return the number of swaps (the inversions)."""
    swaps = 0
    for end in range(len(values) - 1, 0, -1):
        swapped = False
        for index in range(end):
            if values[index] > values[index + 1]:
                values[index], values[index + 1] = values[index + 1], values[index]
                swaps += 1
                swapped = True
        if not swapped:
            break
    return swaps


numbers = [5, 1, 4, 2]
assert bubble_sort(numbers) == 4
assert numbers == [1, 2, 4, 5]
assert bubble_sort([1, 2, 3]) == 0
```

## Variants

- **Shrinking boundary**: remember the last swap position. Everything after it is sorted.
- **Cocktail shaker sort**: alternates direction, which helps small items stuck near the end.
- **Comb sort**: compares items far apart first, then closes the gap.
- **Odd-even sort**: compares odd and even pairs in turn, which suits parallel hardware.

## When to use / signals in a problem

- Teaching, and questions about adjacent swaps or inversions.
- Checking whether data is already sorted.
- For real small inputs, insertion sort does less work.

## Pitfalls

- Without the early exit, the best case is O(n^2) as well.
- Using `>=` in the comparison breaks stability, and equal neighbours would swap for ever in a loop that runs until no swaps happen.
- Going one index too far, because the loop reads `index + 1`.

## Notes

The minimum number of adjacent swaps needed to sort an array is its number of inversions. For large n, count them with a modified merge sort in O(n log n).
