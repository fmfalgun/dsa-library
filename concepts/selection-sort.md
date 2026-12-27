---
slug: selection-sort
kind: concept
title: Selection sort
summary: Finds the smallest remaining item and swaps it into the next position, using at most n - 1 swaps.
type: algorithm
aliases: [select sort]
complexity:
  best: {time: "O(n^2)", space: "O(1)"}
  average: {time: "O(n^2)", space: "O(1)"}
  worst: {time: "O(n^2)", space: "O(1)"}
prerequisites: [arrays, complexity-analysis]
related: [bubble-sort]
tags: [sorting]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

Lay your cards on the table. Pick the smallest and put it first. Pick the smallest of the rest and put it second. Continue until none are left.

## How it works

The array has a sorted front part and an unsorted rest. In each round, scan the rest for its minimum and swap it with the first unsorted item.

Sorting `[29, 10, 14, 37, 13]`:

| Round | Minimum of the rest | Array after the swap |
| --- | --- | --- |
| 1 | 10 | 10 29 14 37 13 |
| 2 | 13 | 10 13 14 37 29 |
| 3 | 14 | 10 13 14 37 29 |
| 4 | 29 | 10 13 14 29 37 |

**Invariant**: after round k, the first k items are the k smallest, in order.

## Operations and complexity

It always makes (n - 1) + (n - 2) + ... + 1 = n(n - 1)/2 comparisons, even on sorted input. It makes at most n - 1 swaps.

Stable: no, in the usual swap version. In place: yes. Adaptive: no.

**Why it is not stable.** In `[2a, 2b, 1]`, the first round swaps 2a with 1, giving `[1, 2b, 2a]`. The two equal items changed order.

## Implementation

```python
"""Selection sort."""


def selection_sort(values):
    """Sort values in place and return the number of swaps made."""
    swaps = 0
    for start in range(len(values) - 1):
        smallest = start
        for index in range(start + 1, len(values)):
            if values[index] < values[smallest]:
                smallest = index
        if smallest != start:
            values[start], values[smallest] = values[smallest], values[start]
            swaps += 1
    return swaps


numbers = [29, 10, 14, 37, 13]
assert selection_sort(numbers) == 3
assert numbers == [10, 13, 14, 29, 37]
assert selection_sort([1, 2, 3]) == 0
```

## Variants

- **Heap sort**: the same idea, but a heap finds the next item in O(log n) instead of O(n).
- **Double selection**: finds the minimum and maximum in each round.
- **Stable version**: inserts the minimum and shifts the others, which costs more writes.
- **Cycle sort**: makes the fewest possible writes to the array.

## When to use / signals in a problem

- Writing is much more expensive than reading, as with some flash memory.
- Only the first k sorted items are needed and k is small: stop after k rounds, for O(n * k).
- Otherwise insertion sort is usually better for small inputs.

## Pitfalls

- Swapping inside the inner loop. Remember the index, and swap once per round.
- Expecting sorted input to be faster. It is not.
- Assuming it is stable.

## Notes

A common exam question asks which simple sort makes the fewest swaps in the worst case: selection sort, with at most n - 1. Another asks which has the same number of comparisons for every input: also selection sort.
