---
slug: b-tree
kind: concept
title: B-tree and B+ tree
summary: Balanced search trees with many keys per node, built to need very few disk reads; the standard database index.
type: data-structure
aliases: [b+ tree, multiway search tree]
complexity:
  search: {time: "O(log n)", space: "O(1)"}
  insert: {time: "O(log n)", space: "O(log n)"}
  delete: {time: "O(log n)", space: "O(log n)"}
prerequisites: [binary-search-tree, binary-search]
related: [red-black-tree]
tags: [trees, searching]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

Reading from a disk is thousands of times slower than reading from memory, and a disk always reads a whole block. So put hundreds of keys in one node that fills a block. With 200 children per node, three levels already reach 8 million keys.

## How it works

**B-tree of order m** (m = the most children a node may have):

- every node has at most m children and m - 1 keys
- every node except the root has at least ceil(m/2) children, or ceil(m/2) - 1 keys if it is a leaf
- the root has at least 2 children, unless it is a leaf
- a node with k children has k - 1 sorted keys, which separate the children's ranges
- all leaves are on the same level

**Search**: find the place among the node's keys, then follow one child.

**Insert**: add the key to the right leaf. If it now has m keys, split it: the middle key moves up to the parent, and the two halves become separate nodes. The parent may overflow in turn. When the root splits, the tree grows by one level. It always grows at the top, which is why all leaves stay level.

Order 3 (at most 2 keys), inserting 10, 20, 30, 40, 50:

```text
10, 20         [10 20]
30             [10 20 30] splits, 20 moves up:

                  [20]
                 /    \
              [10]    [30]

40             [30 40]
50             [30 40 50] splits, 40 moves up:

                 [20 40]
                /   |   \
             [10] [30] [50]
```

**Delete**: remove the key from a leaf. An inner key is first replaced by its predecessor or successor, which is in a leaf. If a node gets too small, borrow a key from a sibling through the parent. If neither sibling can spare one, merge with a sibling and pull the separating key down.

**B+ tree** changes two things:

| | B-tree | B+ tree |
| --- | --- | --- |
| records are in | all nodes | leaves only; inner nodes hold only guide keys |
| leaves linked together | no | yes, in sorted order |
| children per inner node | fewer | more, because keys are small, so the tree is flatter |
| range scan | walks up and down the tree | finds the start, then follows the links |
| leaf split | middle key moves up | middle key is **copied** up |

Databases and file systems mostly use B+ trees.

## Operations and complexity

With t = ceil(m/2) and n keys, the height is at most log base t of (n + 1)/2, counted in edges.

| Operation | Disk reads | CPU time |
| --- | --- | --- |
| search | O(log base m of n) | O(log n), with binary search inside nodes |
| insert, delete | O(log base m of n) | O(m log base m of n) |
| range of r records in a B+ tree | O(log base m of n + r / records per leaf) | |

**Finding the order from the block size** is a standard exam task. For a B+ tree inner node with p child pointers: `p * pointer_size + (p - 1) * key_size <= block_size`. With a 4096-byte block, 8-byte keys and 8-byte pointers: 16p - 8 <= 4096, so p = 256.

## Implementation

```python
"""B-tree search and insertion."""

from bisect import bisect_left


class BTreeNode:
    """Sorted keys, and one more child than keys unless it is a leaf."""

    def __init__(self, keys, children=()):
        """Store the keys and children."""
        self.keys = list(keys)
        self.children = list(children)


class BTree:
    """Ordered set of keys; each node has at most `order` children."""

    def __init__(self, order):
        """Start with one empty leaf; order must be at least 3."""
        if order < 3:
            raise ValueError("order must be at least 3")
        self._order = order
        self.root = BTreeNode([])

    def __contains__(self, key):
        """Return whether key is stored."""
        node = self.root
        while True:
            place = bisect_left(node.keys, key)
            if place < len(node.keys) and node.keys[place] == key:
                return True
            if not node.children:
                return False
            node = node.children[place]

    def insert(self, key):
        """Add key unless it is present; the tree grows only when the root splits."""
        if key in self:
            return
        split = self._insert_below(self.root, key)
        if split is not None:
            middle, right = split
            self.root = BTreeNode([middle], [self.root, right])

    def _insert_below(self, node, key):
        """Insert key under node; return (key to move up, new right node) if it split."""
        place = bisect_left(node.keys, key)
        if not node.children:
            node.keys.insert(place, key)
        else:
            split = self._insert_below(node.children[place], key)
            if split is not None:
                middle, right = split
                node.keys.insert(place, middle)
                node.children.insert(place + 1, right)
        return self._split(node) if len(node.keys) == self._order else None

    @staticmethod
    def _split(node):
        """Cut an overfull node in two; return (middle key, new right node)."""
        middle = len(node.keys) // 2
        right = BTreeNode(node.keys[middle + 1 :], node.children[middle + 1 :])
        middle_key = node.keys[middle]
        node.keys = node.keys[:middle]
        node.children = node.children[: middle + 1]
        return middle_key, right


def leaf_depths(node, depth=0):
    """Return the set of depths at which leaves occur."""
    if not node.children:
        return {depth}
    return set().union(*(leaf_depths(child, depth + 1) for child in node.children))


tree = BTree(order=3)
for key in (10, 20, 30, 40, 50):
    tree.insert(key)
assert tree.root.keys == [20, 40]
assert [child.keys for child in tree.root.children] == [[10], [30], [50]]

large = BTree(order=5)
for key in range(1000):
    large.insert(key * 37 % 1000)
assert all(key in large for key in range(1000)) and 1000 not in large
assert len(leaf_depths(large.root)) == 1  # every leaf is on the same level
```

## Variants

- **B-star tree**: keeps nodes at least two thirds full by sharing keys with siblings before splitting.
- **2-3 tree**: a B-tree of order 3. **2-3-4 tree**: order 4, equivalent to a red-black tree.
- **LSM tree**: collects writes in memory and merges sorted files. Faster writes, used by RocksDB and Cassandra.
- **Bulk loading**: builds a B+ tree from sorted data, bottom up, much faster than single inserts.

## When to use / signals in a problem

- Data on disk or SSD: database indexes (PostgreSQL, MySQL InnoDB, SQLite) and file systems.
- Range queries and sorted scans over large data.
- For exact lookups only, a hash index may be faster, but it cannot do ranges.
- In memory, nodes sized to cache lines can beat binary trees. Rust's `BTreeMap` does this.

## Pitfalls

- Different definitions of "order". Some books use the minimum number of keys or children. Always read the question.
- In a B+ tree leaf split, the key must also stay in the leaf. In an inner node split it moves up and does not stay.
- Splitting the root without creating a new root.
- Random insert order, such as random UUID keys, causes many page splits in databases.

## Notes

For exams, a B-tree of order m and height h (edges) holds at most m^(h+1) - 1 keys and at least 2 * t^h - 1 keys, with t = ceil(m/2). For m = 3 and h = 1 that is 3 to 8 keys.
