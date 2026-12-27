---
slug: two-pointers
kind: concept
title: Two pointers
summary: Move two indices through a sequence so each element is visited a bounded number of times.
type: technique
aliases: [two pointer technique]
prerequisites: [arrays]
tags: [arrays, two-pointers]
status: draft
show_on: [portfolio]
created: 2026-11-18
updated: 2026-12-27
---

## Intuition

Instead of checking every pair (O(n^2)), keep two indices whose movement rules guarantee that no useful pair is skipped.

## How it works

**Opposite ends.** On sorted input, start with one index at each end. To find a pair with a given sum: if the sum is too small, only moving the left index can raise it; if it is too large, only moving the right index can lower it.

Finding a pair with sum 14 in `[2, 3, 5, 8, 11, 15]`:

| left | right | Sum | Move |
| --- | --- | --- | --- |
| 2 | 15 | 17 | too large, right moves |
| 2 | 11 | 13 | too small, left moves |
| 3 | 11 | 14 | found |

**Why no pair is missed.** When `a[left] + a[right]` is too small, `a[left]` was paired with the largest value still possible. So no pair with `a[left]` can work, and it can be dropped. The same holds on the other side.

**Same direction.** A fast index reads and a slow index writes. Everything before the slow index is the finished result. This removes items in place.

**Two sequences.** One index in each, as in the merge step of merge sort.

## Operations and complexity

| Task | Time | Extra space |
| --- | --- | --- |
| pair with a given sum, sorted input | O(n) | O(1) |
| the same on unsorted input | O(n log n) with sorting | depends on the sort |
| three numbers with a given sum | O(n^2) | O(1) after sorting |
| remove duplicates in place | O(n) | O(1) |
| check a palindrome | O(n) | O(1) |

Every step moves an index forward and none moves back, so there are at most n steps in total.

## Implementation

```python
"""Two-pointer techniques: pair sum, triples, removing duplicates, and most water."""


def pair_with_sum(values, target):
    """Return the indices of two items of sorted values that add up to target, or None."""
    left, right = 0, len(values) - 1
    while left < right:
        total = values[left] + values[right]
        if total == target:
            return left, right
        if total < target:
            left += 1
        else:
            right -= 1
    return None


def triples_with_sum(values, target):
    """Return all different triples of values that add up to target, each in ascending order."""
    ordered, found = sorted(values), set()
    for first in range(len(ordered) - 2):
        left, right = first + 1, len(ordered) - 1
        while left < right:
            total = ordered[first] + ordered[left] + ordered[right]
            if total == target:
                found.add((ordered[first], ordered[left], ordered[right]))
            if total <= target:
                left += 1
            else:
                right -= 1
    return sorted(found)


def remove_duplicates(values):
    """Shorten a sorted list in place so that each value appears once."""
    write = 0
    for value in values:
        if write == 0 or value != values[write - 1]:
            values[write] = value
            write += 1
    del values[write:]


def most_water(heights):
    """Return the largest area between two walls: the width times the lower wall."""
    left, right, best = 0, len(heights) - 1, 0
    while left < right:
        best = max(best, (right - left) * min(heights[left], heights[right]))
        if heights[left] < heights[right]:  # the lower wall can never do better
            left += 1
        else:
            right -= 1
    return best


assert pair_with_sum([2, 3, 5, 8, 11, 15], 14) == (1, 4)
assert pair_with_sum([1, 2], 9) is None
assert triples_with_sum([-1, 0, 1, 2, -1, -4], 0) == [(-1, -1, 2), (-1, 0, 1)]
repeated = [1, 1, 2, 3, 3, 3]
remove_duplicates(repeated)
assert repeated == [1, 2, 3]
assert most_water([1, 8, 6, 2, 5, 4, 8, 3, 7]) == 49
```

## Variants

- **Slow and fast**: one index moves twice as fast, to find a cycle or the middle of a linked list.
- **Sliding window**: both indices move the same way and the range between them matters.
- **Three-way partition**: three indices sort an array of three different values.
- **Fixed gap**: two indices stay k apart, to find the k-th item from the end.

## When to use / signals in a problem

Sorted input, pairs or triples with a target sum, in-place partitioning, palindromes.

## Pitfalls

- Opposite ends need sorted input. On unsorted input the answer is silently wrong.
- Sorting loses the original positions. Keep them if the answer needs indices, or use a hash table.
- Moving the wrong index on ties.
- `left <= right` lets one item pair with itself. Use `left < right` for pairs.
- Repeated answers when the input has duplicates.

## Notes

To design a two-pointer solution, ask: "If I move this index, which candidates do I give up, and can I prove that none of them is the answer?" If you cannot, the technique does not fit.
