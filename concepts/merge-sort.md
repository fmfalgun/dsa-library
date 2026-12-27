---
slug: merge-sort
kind: concept
title: Merge sort
summary: Sorts each half recursively and merges the two sorted halves, giving a stable O(n log n) sort in every case.
type: algorithm
aliases: [mergesort]
complexity:
  best: {time: "O(n log n)", space: "O(n)"}
  average: {time: "O(n log n)", space: "O(n)"}
  worst: {time: "O(n log n)", space: "O(n)"}
prerequisites: [divide-and-conquer]
related: [insertion-sort, linked-list]
tags: [sorting, divide-and-conquer, recursion]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

Merging two sorted piles is easy: compare the two top cards, take the smaller, repeat. A pile of one card is already sorted. So split until every pile has one card, then merge back up.

## How it works

1. Split the array in the middle.
2. Sort both halves recursively.
3. Merge: compare the fronts of both halves and take the smaller. When one half runs out, take the rest of the other.

```text
[38, 27, 43, 3]
split   [38, 27]      [43, 3]
split   [38] [27]     [43] [3]
merge   [27, 38]      [3, 43]
merge   [3, 27, 38, 43]
```

The last merge compares 27 with 3 (take 3), 27 with 43 (take 27), 38 with 43 (take 38), and then copies 43.

## Operations and complexity

There are about log2(n) levels, and each level merges n items in total. So T(n) = 2T(n/2) + O(n) = O(n log n), whatever the input order.

| Property | Value |
| --- | --- |
| merging sizes m and k | between min(m, k) and m + k - 1 comparisons |
| extra space | O(n) for the merge buffer, plus O(log n) stack |
| stable | yes, if ties take the left item |
| in place | no |
| adaptive | not in the basic version |

## Implementation

```python
"""Merge sort, and counting inversions with the same merge."""


def merge(left, right):
    """Return (merged list, pairs where a right item comes before a left item)."""
    merged, crossing = [], 0
    left_index = right_index = 0
    while left_index < len(left) and right_index < len(right):
        if left[left_index] <= right[right_index]:  # <= keeps the sort stable
            merged.append(left[left_index])
            left_index += 1
        else:
            merged.append(right[right_index])
            right_index += 1
            crossing += len(left) - left_index  # every remaining left item is larger
    return merged + left[left_index:] + right[right_index:], crossing


def sort_and_count(values):
    """Return (sorted copy of values, number of inversions in values)."""
    if len(values) <= 1:
        return list(values), 0
    middle = len(values) // 2
    left, left_count = sort_and_count(values[:middle])
    right, right_count = sort_and_count(values[middle:])
    merged, crossing = merge(left, right)
    return merged, left_count + right_count + crossing


assert sort_and_count([38, 27, 43, 3]) == ([3, 27, 38, 43], 4)
assert sort_and_count([]) == ([], 0)
assert sort_and_count([5, 4, 3, 2, 1])[1] == 10
```

If you only need sorting, drop the counts.

## Variants

- **Bottom-up**: merges runs of 1, 2, 4, ... with loops and no recursion.
- **Natural merge sort**: starts from runs that are already sorted.
- **Timsort**: natural merge sort plus insertion sort. Python's original built-in sort and Java's sort for objects are based on it.
- **External merge sort**: sorts files larger than memory by sorting chunks and merging them from disk.
- **k-way merge**: merges k lists with a heap in O(n log k).
- **On linked lists**: merges by changing links, with no extra array.

## When to use / signals in a problem

- You need stability or a guaranteed O(n log n).
- Sorting linked lists, or data too large for memory.
- Counting inversions, or pairs across the middle.

## Pitfalls

- Using `<` instead of `<=` when comparing left with right breaks stability.
- Forgetting to copy what is left when one half ends.
- Allocating a new buffer at every level in C or C++. Allocate one and reuse it.
- Sorting a linked list by index, which makes every access O(n).

## Notes

- Exactly, the worst case makes n * ceil(log2 n) - 2^ceil(log2 n) + 1 comparisons: 5 for n = 4 and 17 for n = 8.
- No comparison sort can beat this growth. There are n! possible orders, and a decision tree with n! leaves has depth at least log2(n!) = Omega(n log n).
