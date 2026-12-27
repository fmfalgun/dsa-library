---
slug: fenwick-tree
kind: concept
title: Fenwick tree
summary: An array that uses the lowest set bit of each index to give prefix sums and point updates in O(log n) with little code.
type: data-structure
aliases: [binary indexed tree]
complexity:
  build: {time: "O(n)", space: "O(n)"}
  prefix-sum: {time: "O(log n)", space: "O(1)"}
  point-update: {time: "O(log n)", space: "O(1)"}
prerequisites: [arrays, complexity-analysis]
related: [segment-tree]
tags: [segment-trees, prefix-sums, bit-manipulation]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

Any number is a sum of powers of two: 13 = 8 + 4 + 1. So the sum of the first 13 items can be made from a block of 8, a block of 4 and a block of 1. A Fenwick tree stores exactly the blocks this needs.

## How it works

Positions start at 1. Cell i stores the sum of the last `lowbit(i)` items ending at i, where `lowbit(i) = i & -i` is the value of the lowest set bit.

| i | Binary | lowbit | Cell covers |
| --- | --- | --- | --- |
| 1 | 0001 | 1 | 1 |
| 2 | 0010 | 2 | 1 to 2 |
| 3 | 0011 | 1 | 3 |
| 4 | 0100 | 4 | 1 to 4 |
| 5 | 0101 | 1 | 5 |
| 6 | 0110 | 2 | 5 to 6 |
| 7 | 0111 | 1 | 7 |
| 8 | 1000 | 8 | 1 to 8 |

- **Prefix sum up to i**: add cell i, then remove the lowest bit, `i -= lowbit(i)`, until 0. For 7: cells 7, 6, 4, covering 7, 5 to 6, and 1 to 4.
- **Add to item i**: change cell i, then `i += lowbit(i)`, until past the end. For 3 with n = 8: cells 3, 4, 8. These are all the cells that cover item 3.
- **Range sum l to r**: `prefix(r) - prefix(l - 1)`.

**Why `i & -i` works.** In two's complement, -i flips all bits and adds 1. Everything above the lowest set bit becomes the opposite, and that bit and the zeros below stay the same. The AND keeps only that bit.

## Operations and complexity

| Operation | Time |
| --- | --- |
| prefix sum, range sum | O(log n) |
| add to one item | O(log n) |
| build with n updates | O(n log n) |
| build by passing sums to the parent | O(n) |
| find the first position where the prefix sum reaches x | O(log n), if no item is negative |

Space is n + 1 cells, half or less of what a segment tree needs.

## Implementation

```python
"""Fenwick tree for sums, and its use for counting inversions."""


class FenwickTree:
    """Prefix sums with point updates; positions run from 1 to size."""

    def __init__(self, values):
        """Build in O(n) by passing each cell's sum on to the next cell that covers it."""
        self._cells = [0, *values]
        for index in range(1, len(self._cells)):
            parent = index + (index & -index)
            if parent < len(self._cells):
                self._cells[parent] += self._cells[index]

    def add(self, position, amount):
        """Add amount to the item at position (at least 1)."""
        while position < len(self._cells):
            self._cells[position] += amount
            position += position & -position

    def prefix_sum(self, position):
        """Return the sum of the items 1 .. position; 0 for position 0."""
        total = 0
        while position > 0:
            total += self._cells[position]
            position -= position & -position
        return total

    def range_sum(self, first, last):
        """Return the sum of the items first .. last, both included."""
        return self.prefix_sum(last) - self.prefix_sum(first - 1)


def count_inversions(values):
    """Return the number of pairs that are in the wrong order, in O(n log n)."""
    rank = {value: position for position, value in enumerate(sorted(set(values)), start=1)}
    seen = FenwickTree([0] * len(rank))
    inversions = 0
    for count, value in enumerate(values):
        inversions += count - seen.prefix_sum(rank[value])  # earlier values that are larger
        seen.add(rank[value], 1)
    return inversions


tree = FenwickTree([2, 1, 5, 3, 4, 7, 6, 8])
assert tree.prefix_sum(7) == 28 and tree.range_sum(3, 5) == 12
tree.add(3, 10)
assert tree.range_sum(3, 5) == 22 and tree.prefix_sum(2) == 3
assert count_inversions([5, 2, 4, 6, 1]) == 6
```

## Variants

- **Range add, point read**: store differences. Add x at l and -x at r + 1, and read an item as a prefix sum.
- **Range add, range sum**: two Fenwick trees.
- **Two-dimensional**: nested loops, O(log n * log m).
- **Other operations**: XOR works like a sum. Minimum and maximum work only for prefixes, and only if values never get worse.
- **k-th smallest**: with counts per value, walk down the powers of two in O(log n).

## When to use / signals in a problem

- Prefix or range sums mixed with updates.
- Counting inversions, or "how many earlier items are smaller?". Compress large values to ranks first.
- Prefer it to a segment tree when it is enough: shorter code and faster in practice.

## Pitfalls

- Position 0: `0 & -0` is 0, so `add(0, x)` never ends. Always start at 1.
- `add` changes an item by an amount. To set a new value, add the difference to the old one.
- Using it for general range minimum, which cannot be computed by subtracting.
- Overflow of sums in languages with fixed-size integers.

## Notes

It is only a sum over prefixes, so range queries need an operation that can be undone, such as subtraction for sums or XOR for XOR. A segment tree does not have this limit.
