---
slug: heap-sort
kind: concept
title: Heap sort
summary: Builds a max-heap and repeatedly moves the largest item to the end, giving O(n log n) in place.
type: algorithm
aliases: [heapsort]
complexity:
  best: {time: "O(n log n)", space: "O(1)"}
  average: {time: "O(n log n)", space: "O(1)"}
  worst: {time: "O(n log n)", space: "O(1)"}
prerequisites: [heap]
related: [selection-sort, quick-sort, merge-sort]
tags: [sorting, heaps]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

Selection sort spends O(n) finding the next largest item. A heap finds it in O(log n). Heap sort is selection sort with a better way to select.

## How it works

1. Turn the array into a max-heap in O(n). The largest item is now at index 0.
2. Swap index 0 with the last item of the heap. That item is now in its final place.
3. Shrink the heap by one and sift the new root down.
4. Repeat until the heap has one item.

Sorting `[4, 10, 3, 5, 1]`; the part after `|` is finished:

```text
build       10  5  3  4  1
swap 10      5  4  3  1 | 10
swap 5       4  1  3 | 5  10
swap 4       3  1 | 4  5  10
swap 3       1 | 3  4  5  10
```

Each line shows the array after the swap and the sift down.

**Why a max-heap for ascending order?** The largest item belongs at the end, which is exactly the slot that the shrinking heap frees.

## Operations and complexity

| Step | Time |
| --- | --- |
| build the heap | O(n) |
| n - 1 removals | O(log n) each |
| total | O(n log n) in every case with distinct items |

If all items are equal, no sift moves anything, and it runs in O(n).

Stable: no. In place: yes. Adaptive: no.

| Compared with | Better | Worse |
| --- | --- | --- |
| quick sort | no O(n^2) worst case | slower on average, because it jumps around in memory |
| merge sort | O(1) extra space | not stable |

## Implementation

```python
"""Heap sort."""


def sift_down(values, root, size):
    """Move values[root] down until it is not smaller than its children in values[:size]."""
    while True:
        largest = root
        for child in (2 * root + 1, 2 * root + 2):
            if child < size and values[child] > values[largest]:
                largest = child
        if largest == root:
            return
        values[root], values[largest] = values[largest], values[root]
        root = largest


def heap_sort(values):
    """Sort values in place in ascending order."""
    size = len(values)
    for root in reversed(range(size // 2)):
        sift_down(values, root, size)
    for end in range(size - 1, 0, -1):
        values[0], values[end] = values[end], values[0]
        sift_down(values, 0, end)


for sample in ([4, 10, 3, 5, 1], [], [1], [2, 2, 1, 1], list(range(100, 0, -1))):
    expected = sorted(sample)
    heap_sort(sample)
    assert sample == expected
```

## Variants

- **Bottom-up heap sort**: sifts to a leaf first and then climbs back, using fewer comparisons.
- **Partial heap sort**: stop after k removals to get the k largest in O(n + k log n).
- **Smoothsort**: close to O(n) on nearly sorted data, but complicated.
- **Introsort**: uses heap sort as the safe fallback for quick sort.

## When to use / signals in a problem

- Little memory and a guaranteed O(n log n), as in embedded or real-time systems.
- You need only the largest or smallest few items in order.

## Pitfalls

- Passing the full size to `sift_down` during removals, which pulls finished items back into the heap.
- Building with a min-heap, which gives descending order.
- Building from index 0 upwards with sift down. It must go from the last parent back to the root.

## Notes

Exams often ask for the array after building the heap. Do it from the last non-leaf, index n // 2 - 1, back to 0. Inserting items one at a time can give a different, but also valid, heap.
