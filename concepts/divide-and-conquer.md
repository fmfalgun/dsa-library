---
slug: divide-and-conquer
kind: concept
title: Divide and conquer
summary: Splits a problem into independent smaller problems of the same kind, solves them, and combines their answers.
type: paradigm
aliases: [divide and conquer algorithm]
prerequisites: [recursion, complexity-analysis]
related: [dynamic-programming]
tags: [divide-and-conquer, recursion]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

To count votes in a country, each state counts its own, and then the state totals are added. The states work independently, and combining is much easier than counting everything in one place.

## How it works

1. **Divide** the input into smaller parts of the same kind.
2. **Conquer** each part recursively, down to a base case.
3. **Combine** the partial answers.

The hard work can sit in different steps: merge sort divides trivially and works in the combine step, while quicksort works in the divide step and has nothing to combine.

**Worked example: maximum subarray sum.** Split the array in the middle. The best subarray is entirely in the left half, entirely in the right half, or crosses the middle. The first two are recursive calls. The crossing one is the best sum ending at the middle plus the best sum starting just after it, found in O(n). So T(n) = 2T(n/2) + O(n) = O(n log n).

For `[-2, 1, -3, 4, -1, 2, 1, -5, 4]` the answer is 6, from `4, -1, 2, 1`.

## Operations and complexity

With a parts of size n/b and f(n) work to divide and combine, T(n) = a T(n/b) + f(n). The master theorem in complexity-analysis solves it.

| Algorithm | Recurrence | Time |
| --- | --- | --- |
| binary search | T(n/2) + O(1) | O(log n) |
| merge sort | 2T(n/2) + O(n) | O(n log n) |
| quicksort, even splits | 2T(n/2) + O(n) | O(n log n) |
| maximum subarray | 2T(n/2) + O(n) | O(n log n) |
| Karatsuba multiplication | 3T(n/2) + O(n) | O(n^1.585) |
| Strassen matrix product | 7T(n/2) + O(n^2) | O(n^2.807) |
| closest pair of points | 2T(n/2) + O(n) | O(n log n) |

## Implementation

```python
"""Maximum subarray sum by divide and conquer, checked against Kadane's scan."""


def best_prefix_sum(values):
    """Return the largest sum of a non-empty prefix of values."""
    best = running = values[0]
    for value in values[1:]:
        running += value
        best = max(best, running)
    return best


def max_subarray(values):
    """Return the largest sum of a non-empty contiguous part of values."""
    if len(values) == 1:
        return values[0]
    middle = len(values) // 2
    left, right = values[:middle], values[middle:]
    crossing = best_prefix_sum(left[::-1]) + best_prefix_sum(right)
    return max(max_subarray(left), max_subarray(right), crossing)


def kadane(values):
    """Return the same answer in O(n): extend the current run or start again."""
    best = current = values[0]
    for value in values[1:]:
        current = max(value, current + value)
        best = max(best, current)
    return best


sample = [-2, 1, -3, 4, -1, 2, 1, -5, 4]
assert max_subarray(sample) == kadane(sample) == 6
assert max_subarray([-3, -1, -2]) == kadane([-3, -1, -2]) == -1
```

Kadane's scan is the better solution here. The divide and conquer version is still useful, because its combine step is what a segment tree uses to answer this question for any range.

## Variants

- **Decrease and conquer**: only one smaller problem, as in binary search and quickselect.
- **Dynamic programming**: use it when the smaller problems overlap.
- **Parallel**: independent parts can run on different cores or machines, as in MapReduce.
- **Meet in the middle**: solve two halves by brute force and join them, turning 2^n into about 2^(n/2).

## When to use / signals in a problem

- The parts do not depend on each other.
- Combining is cheaper than solving the whole.
- "Count pairs (i, j) with i < j and some condition" often fits a modified merge sort.

## Pitfalls

- Missing answers that cross the split point.
- Repeating overlapping subproblems, which can become exponential.
- Very uneven splits, which lose the O(log n) depth.
- Recursing down to size 1 when a simple loop is faster on small parts.

## Notes

With equal splits there are about log2(n) levels. If each level does O(n) work in total, the result is O(n log n). Drawing this recursion tree often answers the question faster than the master theorem.
