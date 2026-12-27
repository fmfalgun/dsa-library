---
slug: insertion-sort
kind: concept
title: Insertion sort
summary: Grows a sorted front part by inserting each next item into its place; very fast on small or nearly sorted input.
type: algorithm
aliases: [straight insertion]
complexity:
  best: {time: "O(n)", space: "O(1)"}
  average: {time: "O(n^2)", space: "O(1)"}
  worst: {time: "O(n^2)", space: "O(1)"}
prerequisites: [arrays, complexity-analysis]
related: [bubble-sort, selection-sort]
tags: [sorting]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

It is how most people sort playing cards in their hand. Take the next card, move the larger cards one place to the right, and slide the new card into the gap.

## How it works

Items before index i are sorted. Save `values[i]`, shift every larger item one place right, and put the saved item in the gap.

Sorting `[5, 2, 4, 6, 1]`:

| Item inserted | Array after | Shifts |
| --- | --- | --- |
| 2 | 2 5 4 6 1 | 1 |
| 4 | 2 4 5 6 1 | 1 |
| 6 | 2 4 5 6 1 | 0 |
| 1 | 1 2 4 5 6 | 4 |

## Operations and complexity

| Case | Comparisons | Shifts |
| --- | --- | --- |
| best: sorted | n - 1 | 0 |
| average | about n^2/4 | n(n - 1)/4 |
| worst: reversed | n(n - 1)/2 | n(n - 1)/2 |

The exact cost is O(n + I), where I is the number of inversions. If every item is at most k places from its final position, the time is O(n * k).

Stable: yes. In place: yes. Adaptive: yes. Online: yes, it can sort items as they arrive.

## Implementation

```python
"""Insertion sort."""


def insertion_sort(values):
    """Sort values in place and return the number of shifts (the inversions)."""
    shifts = 0
    for index in range(1, len(values)):
        current = values[index]
        gap = index
        while gap > 0 and values[gap - 1] > current:
            values[gap] = values[gap - 1]
            gap -= 1
            shifts += 1
        values[gap] = current
    return shifts


numbers = [5, 2, 4, 6, 1]
assert insertion_sort(numbers) == 6
assert numbers == [1, 2, 4, 5, 6]
assert insertion_sort([1, 2, 3]) == 0
```

## Variants

- **Binary insertion sort**: finds the place with binary search, so O(n log n) comparisons, but still O(n^2) shifts.
- **Shell sort**: runs insertion sort over items far apart first, which removes many inversions at once.
- **On linked lists**: inserting needs no shifting, but finding the place is still O(n).
- **Hybrid sorts**: Timsort, introsort and many merge sorts switch to it for small parts.

## When to use / signals in a problem

- Small arrays, up to a few dozen items.
- Data that is almost sorted.
- Items arriving one at a time that must stay sorted.

## Pitfalls

- Using `>=` in the while condition breaks stability.
- Checking `values[gap - 1]` before `gap > 0`. In Python, index -1 silently reads the last item.
- Forgetting to save the current item before shifting over it.

## Notes

It beats O(n log n) sorts on small inputs because its inner loop is simple, uses neighbouring memory, and has no recursion or extra array. This is why library sorts use it as the final stage.
