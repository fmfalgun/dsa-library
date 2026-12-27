---
slug: prefix-sums
kind: concept
title: Prefix sums and difference arrays
summary: Precomputes running totals so any range sum takes O(1); the reverse idea applies many range updates in O(1) each.
type: technique
aliases: [cumulative sums, difference array, prefix sum]
complexity:
  build: {time: "O(n)", space: "O(n)"}
  range-sum: {time: "O(1)", space: "O(1)"}
  difference-range-add: {time: "O(1)", space: "O(1)"}
prerequisites: [arrays, hash-table]
related: [sliding-window, fenwick-tree]
tags: [prefix-sums, arrays]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

A car's odometer shows the total distance so far. To find how far you drove between two towns, subtract the two readings. You do not need to add up the days in between.

## How it works

**Prefix sums.** Let `prefix[i]` be the sum of the first i items, so `prefix[0] = 0` and `prefix[i + 1] = prefix[i] + a[i]`. The sum of positions l to r, both included, is `prefix[r + 1] - prefix[l]`.

For `a = [3, 1, 4, 1, 5]`, prefix is `[0, 3, 4, 8, 9, 14]`. The sum of positions 1 to 3 is 9 - 3 = 6, which is 1 + 4 + 1.

**Difference array.** This is the reverse. To add x to positions l to r, record +x at l and -x at r + 1. After all updates, a running total gives the final values. For 5 items, "add 2 to 1..3" and "add 3 to 2..4":

| Position | 0 | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- | --- |
| difference | 0 | 2 | 3 | 0 | -2 | -3 |
| running total | 0 | 2 | 5 | 5 | 3 | unused |

**Counting subarrays with sum k.** A subarray from i to j - 1 has sum k when `prefix[j] - prefix[i] = k`. So while scanning, count how many earlier prefixes equal `current - k`, using a hash table. This works with negative numbers, where a sliding window does not.

**Two dimensions.** Let `P[r][c]` be the sum of the rectangle above and to the left. The sum of any rectangle uses four corners: add the whole, subtract the top and left parts, and add back the corner that was subtracted twice.

## Operations and complexity

| Task | Time | Space |
| --- | --- | --- |
| build | O(n) | O(n) |
| range sum | O(1) | O(1) |
| change one item | O(n) to repair | |
| q range additions with a difference array | O(n + q) | O(n) |
| count subarrays with sum k | O(n) expected | O(n) |
| 2D build, then rectangle sum | O(rows * columns), then O(1) | O(rows * columns) |

## Implementation

```python
"""Prefix sums in one and two dimensions, a difference array, and subarray counting."""

from collections import Counter
from itertools import accumulate


def build_prefix(values):
    """Return a list where entry i is the sum of the first i values."""
    return [0, *accumulate(values)]


def range_sum(prefix, left, right):
    """Return the sum of positions left .. right, both included."""
    return prefix[right + 1] - prefix[left]


def apply_range_additions(size, additions):
    """Return size zeros after adding amount to left .. right for each (left, right, amount)."""
    difference = [0] * (size + 1)
    for left, right, amount in additions:
        difference[left] += amount
        difference[right + 1] -= amount
    return list(accumulate(difference))[:size]


def count_subarrays_with_sum(values, target):
    """Return how many non-empty contiguous parts of values add up to target."""
    earlier = Counter([0])  # the empty prefix
    current = found = 0
    for value in values:
        current += value
        found += earlier[current - target]
        earlier[current] += 1
    return found


def build_grid_prefix(grid):
    """Return a table where entry [r][c] is the sum of the first r rows and c columns."""
    prefix = [[0] * (len(grid[0]) + 1)]
    for row in grid:
        row_totals = build_prefix(row)
        prefix.append([above + total for above, total in zip(prefix[-1], row_totals)])
    return prefix


def rectangle_sum(prefix, top_left, bottom_right):
    """Return the sum of the rectangle between two corners, both included."""
    (top, left), (bottom, right) = top_left, bottom_right
    whole, above = prefix[bottom + 1][right + 1], prefix[top][right + 1]
    beside, corner = prefix[bottom + 1][left], prefix[top][left]
    return whole - above - beside + corner


totals = build_prefix([3, 1, 4, 1, 5])
assert totals == [0, 3, 4, 8, 9, 14] and range_sum(totals, 1, 3) == 6
assert apply_range_additions(5, [(1, 3, 2), (2, 4, 3)]) == [0, 2, 5, 5, 3]
assert count_subarrays_with_sum([1, -1, 1, 1], 1) == 5
grid = build_grid_prefix([[1, 2, 3], [4, 5, 6], [7, 8, 9]])
assert rectangle_sum(grid, (1, 1), (2, 2)) == 5 + 6 + 8 + 9
```

## Variants

- **Prefix XOR**: works the same way, because XOR undoes itself.
- **Prefix products**: need care with zeros. "Product except self" uses a prefix and a suffix product.
- **Prefix maximum**: useful for prefixes only. A maximum cannot be subtracted, so it does not give ranges.
- **Remainders**: two prefixes with the same remainder mod k enclose a sum divisible by k.
- **2D difference array**: four marks per rectangle update.

## When to use / signals in a problem

- Many range sums on data that does not change.
- "Number of subarrays with sum k", or with a sum divisible by k.
- Equal numbers of two things: count one as +1 and the other as -1, and look for sum 0.
- All updates come first and the queries later: difference array.
- Updates and queries mixed: Fenwick tree or segment tree.

## Pitfalls

- Being off by one. The extra 0 at the start removes the special case for l = 0.
- Forgetting the empty prefix when counting subarrays.
- Overflow: sums need 64-bit integers in most languages.
- A difference array needs one extra slot for r + 1.
- Rounding errors add up with floats.

## Notes

Prefix sums and differences are inverses of each other, like integration and differentiation. Taking the difference of the prefix sums gives back the original array.
