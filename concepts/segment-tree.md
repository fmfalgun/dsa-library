---
slug: segment-tree
kind: concept
title: Segment tree
summary: A binary tree over array ranges that answers sum, minimum or maximum queries and handles updates in O(log n).
type: data-structure
aliases: [segtree]
complexity:
  build: {time: "O(n)", space: "O(n)"}
  range-query: {time: "O(log n)", space: "O(1)"}
  point-update: {time: "O(log n)", space: "O(1)"}
  range-update-lazy: {time: "O(log n)", space: "O(log n)"}
prerequisites: [divide-and-conquer, binary-tree]
related: [heap]
tags: [segment-trees, trees, arrays]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

A company wants sales totals for any period, and past figures are sometimes corrected. Adding up all days each time is slow. Keep totals per week, month and year instead. A long period is a few of these blocks, and a correction changes only one block of each size.

## How it works

Each leaf holds one array item. Each inner node holds the combined value of its two children. The root covers the whole array.

For sums over `[2, 1, 5, 3]`:

```text
             11 [0..3]
           /          \
      3 [0..1]      8 [2..3]
       /    \        /    \
      2      1      5      3
```

- **Update** an item: change the leaf, then recompute every node on the way up. That is log2(n) nodes.
- **Query** a range: it is covered by at most about 2 log2(n) nodes. The sum of positions 1 to 3 is 1 + 8 = 9.

**What can be combined?** Any associative operation: sum, minimum, maximum, gcd, product, XOR, matrix product. You also need an identity value for empty ranges: 0 for a sum, infinity for a minimum.

**Lazy propagation** makes range updates fast. When an update covers a node's whole range, change that node and leave a note for its children. Pass the note down only when a later operation needs to go below that node.

**Layout.** In the bottom-up version, the leaves are at positions n to 2n - 1, and node i has children 2i and 2i + 1. The parent is i // 2.

## Operations and complexity

| Structure | Build | Range query | Point update | Range update |
| --- | --- | --- | --- | --- |
| plain array | none | O(n) | O(1) | O(n) |
| prefix sums | O(n) | O(1) | O(n) | O(n) |
| Fenwick tree | O(n) | O(log n) | O(log n) | O(log n) for sums |
| segment tree | O(n) | O(log n) | O(log n) | O(log n) with lazy notes |
| sparse table | O(n log n) | O(1) for min and max | rebuild | rebuild |

The bottom-up version uses 2n cells. The recursive version is usually given 4n.

## Implementation

```python
"""Segment trees: bottom-up for point updates, recursive with lazy notes for range updates."""


class SegmentTree:
    """Range queries for any associative operation, with point updates."""

    def __init__(self, values, combine, identity):
        """Build the tree in O(n); identity must not change values when combined."""
        self._size = len(values)
        self._combine = combine
        self._identity = identity
        self._nodes = [identity] * self._size + list(values)
        for index in range(self._size - 1, 0, -1):
            self._nodes[index] = combine(self._nodes[2 * index], self._nodes[2 * index + 1])

    def update(self, position, value):
        """Replace the item at position."""
        index = position + self._size
        self._nodes[index] = value
        while index > 1:
            index //= 2
            self._nodes[index] = self._combine(self._nodes[2 * index], self._nodes[2 * index + 1])

    def query(self, start, stop):
        """Return the combined value of the items in [start, stop)."""
        left_result = right_result = self._identity
        left, right = start + self._size, stop + self._size
        while left < right:
            if left % 2 == 1:  # a right child: take it and move past it
                left_result = self._combine(left_result, self._nodes[left])
                left += 1
            if right % 2 == 1:
                right -= 1
                right_result = self._combine(self._nodes[right], right_result)
            left //= 2
            right //= 2
        return self._combine(left_result, right_result)


class RangeAddTree:
    """Sums over ranges, with "add to every item of a range" updates."""

    def __init__(self, size):
        """Create size items, all zero."""
        self._size = size
        self._sums = [0] * (4 * size)
        self._notes = [0] * (4 * size)  # amount each node still owes its children

    def add(self, start, stop, amount):
        """Add amount to every item in [start, stop)."""
        self._add(1, (0, self._size), (start, stop), amount)

    def total(self, start, stop):
        """Return the sum of the items in [start, stop)."""
        return self._total(1, (0, self._size), (start, stop))

    def _add(self, node, covered, wanted, amount):
        """Apply amount to the overlap of the node's range and the wanted range."""
        low, high = covered
        overlap = min(high, wanted[1]) - max(low, wanted[0])
        if overlap <= 0:
            return
        self._sums[node] += overlap * amount
        if overlap == high - low:
            self._notes[node] += amount
            return
        middle = (low + high) // 2
        self._add(2 * node, (low, middle), wanted, amount)
        self._add(2 * node + 1, (middle, high), wanted, amount)

    def _total(self, node, covered, wanted):
        """Return the sum over the overlap of the node's range and the wanted range."""
        low, high = covered
        overlap = min(high, wanted[1]) - max(low, wanted[0])
        if overlap <= 0:
            return 0
        if overlap == high - low:
            return self._sums[node]
        middle = (low + high) // 2
        below = self._total(2 * node, (low, middle), wanted) + self._total(2 * node + 1, (middle, high), wanted)
        return below + overlap * self._notes[node]


sums = SegmentTree([2, 1, 5, 3], lambda first, second: first + second, 0)
assert sums.query(1, 4) == 9 and sums.query(2, 2) == 0
sums.update(1, 10)
assert sums.query(0, 4) == 20
minimums = SegmentTree([4, 2, 7, 1, 9], min, float("inf"))
assert minimums.query(0, 3) == 2 and minimums.query(2, 5) == 1

lazy, plain = RangeAddTree(10), [0] * 10
for start, stop, amount in [(0, 5, 3), (2, 9, 4), (4, 5, -1), (0, 10, 2)]:
    lazy.add(start, stop, amount)
    plain[start:stop] = [value + amount for value in plain[start:stop]]
assert all(lazy.total(low, high) == sum(plain[low:high]) for low in range(10) for high in range(low, 11))
```

`RangeAddTree` never moves its notes down. A query adds them on its way instead. This works for adding, because the order of additions does not matter. For updates such as "set all to x", the notes must be pushed down.

## Variants

- **Dynamic**: creates nodes only when needed, for positions up to 10^9.
- **Persistent**: keeps old versions, adding O(log n) nodes per update.
- **Merge sort tree**: each node stores its range sorted, to count values below x in a range.
- **Two-dimensional**: a tree of trees, with O(log^2 n) queries.
- **Descending**: walks down from the root to find, for example, the first position where a prefix sum reaches x.

## When to use / signals in a problem

- Many range queries mixed with updates.
- Minimum or maximum with updates, which prefix sums cannot do.
- Without updates, prefix sums (for sums) or a sparse table (for min and max) are simpler.
- For sums with point updates only, a Fenwick tree is shorter.

## Pitfalls

- Mixing `[start, stop)` with `[start, stop]`.
- A wrong identity, such as 0 for a minimum.
- Combining in the wrong order for operations like matrix product. That is why `query` keeps two results.
- Too small an array for the recursive version. Use 4n.
- Forgetting to multiply by the range length when adding to a sum node.

## Notes

At most two nodes per level are only partly covered by a query, the ones at its left and right ends. This is why a query takes O(log n) steps and not more.
