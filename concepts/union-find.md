---
slug: union-find
kind: concept
title: Union-find
summary: Keeps items in disjoint groups and answers "are these two connected?" in almost constant time while groups merge.
type: data-structure
aliases: [disjoint set union, dsu, disjoint-set forest]
complexity:
  find: {time: "O(alpha(n)) amortized", space: "O(1)"}
  union: {time: "O(alpha(n)) amortized", space: "O(1)"}
  build: {time: "O(n)", space: "O(n)"}
prerequisites: [arrays, amortized-analysis]
related: [graph-representation]
tags: [union-find, graphs]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

Each group of friends chooses one representative. To check whether two people are in the same group, ask for their representatives and compare. When two groups merge, one representative starts reporting to the other.

## How it works

Every item stores a parent. A root is its own parent and represents its group.

- `find(x)`: follow parents up to the root.
- `union(a, b)`: find both roots, and if they differ, make one the parent of the other.

Without care the trees can become long chains, and `find` becomes O(n). Two improvements fix this:

1. **Union by size (or rank)**: attach the smaller tree under the larger. An item only gets deeper when its tree at least doubles, so the depth is at most log2(n).
2. **Path compression**: after finding the root, point the visited items closer to it.

Trace with items 0 to 4:

| Operation | Groups | Parents of 0 1 2 3 4 |
| --- | --- | --- |
| start | {0} {1} {2} {3} {4} | 0 1 2 3 4 |
| union(0, 1) | {0, 1} {2} {3} {4} | 0 0 2 3 4 |
| union(2, 3) | {0, 1} {2, 3} {4} | 0 0 2 2 4 |
| union(1, 3) | {0, 1, 2, 3} {4} | 0 0 0 2 4 |

## Operations and complexity

| Version | Worst single find | Amortized |
| --- | --- | --- |
| no improvement | O(n) | O(n) |
| union by size only | O(log n) | O(log n) |
| path compression only | O(n) | O(log n) |
| both | O(log n) | O(alpha(n)) |

alpha is the inverse Ackermann function. It is at most 4 for any n that could ever be stored, so treat it as a constant, although it is not exactly O(1).

## Implementation

```python
"""Union-find with union by size and path halving."""


class UnionFind:
    """Disjoint groups over the items 0 .. count - 1."""

    def __init__(self, count):
        """Put every item in its own group."""
        self._parent = list(range(count))
        self._size = [1] * count
        self.group_count = count

    def find(self, item):
        """Return the representative of the item's group, shortening the path."""
        while self._parent[item] != item:
            self._parent[item] = self._parent[self._parent[item]]
            item = self._parent[item]
        return item

    def union(self, first, second):
        """Merge the two groups; return False if they were already one group."""
        large, small = self.find(first), self.find(second)
        if large == small:
            return False
        if self._size[large] < self._size[small]:
            large, small = small, large
        self._parent[small] = large
        self._size[large] += self._size[small]
        self.group_count -= 1
        return True

    def connected(self, first, second):
        """Return whether both items are in the same group."""
        return self.find(first) == self.find(second)


groups = UnionFind(5)
assert groups.union(0, 1) and groups.union(2, 3)
assert not groups.connected(0, 3)
assert groups.union(1, 3)
assert groups.connected(0, 2) and not groups.connected(0, 4)
assert not groups.union(0, 3)  # already connected: this edge would close a cycle
assert groups.group_count == 2
```

Path halving, used here, points every second item on the path to its grandparent. It has the same bound as full compression and needs no recursion.

## Variants

- **Rollback**: union by size without compression, so the last union can be undone. Used for offline dynamic connectivity.
- **Weighted**: stores an offset to the parent, to answer "how far is a from b?".
- **With group data**: keep a sum, minimum or maximum at each root.
- **Parity**: tracks which of two sides an item is on, to detect odd cycles.

## When to use / signals in a problem

- Connections are only added, with connectivity questions in between.
- Kruskal's minimum spanning tree.
- Detecting a cycle in an undirected graph.
- Merging accounts, islands, or equal variables.
- If connections are also removed, process the queries backwards so that removals become additions.

## Pitfalls

- Joining the items instead of their roots: `parent[a] = b` breaks groups.
- Comparing `parent[a] == parent[b]` instead of calling `find`.
- Reading `size` from an item that is not a root.
- It cannot detect cycles in directed graphs. Use DFS or topological sort.

## Notes

A forest with n vertices and m successful unions has n - m groups. This gives a quick count of connected components.
