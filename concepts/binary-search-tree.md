---
slug: binary-search-tree
kind: concept
title: Binary search tree
summary: A binary tree where smaller keys go left and larger keys go right, so search, insert and delete follow one path.
type: data-structure
aliases: [bst]
complexity:
  search: {time: "O(h)", space: "O(1)"}
  insert: {time: "O(h)", space: "O(1)"}
  delete: {time: "O(h)", space: "O(1)"}
  sorted-traversal: {time: "O(n)", space: "O(h)"}
variant_of: binary-tree
tags: [trees, searching]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

It is binary search turned into a structure. At each node you ask "smaller or larger?" and drop one whole side. Unlike a sorted array, inserting does not shift anything: you only attach a new leaf.

## How it works

**The rule**: for every node, all keys in its left subtree are smaller and all keys in its right subtree are larger. This covers whole subtrees, not just the direct children. As a result, inorder traversal gives sorted keys.

Inserting 50, 30, 70, 20, 40, 60, 80 gives:

```text
          50
        /    \
      30      70
     /  \    /  \
   20   40  60   80
```

**Search 60**: 60 > 50 go right, 60 < 70 go left, found. Three comparisons for seven keys.

**Insert**: search for the key, and attach a new node where the search falls off the tree.

**Delete** has three cases:

1. Leaf: remove it.
2. One child: replace the node with that child.
3. Two children: copy in the inorder successor (the smallest key of the right subtree), then delete the successor. It has no left child, so this is case 1 or 2.

Deleting 50 above puts 60 at the root and removes the old 60, which was a leaf.

**Successor of a node**: if it has a right subtree, the leftmost node there. Otherwise, the closest ancestor for which the node lies in the left subtree.

## Operations and complexity

| Operation | Average (random inserts) | Worst case |
| --- | --- | --- |
| search, insert, delete | O(log n) | O(n) |
| minimum, maximum, successor | O(log n) | O(n) |
| sorted traversal | O(n) | O(n) |
| range query with k results | O(log n + k) | O(n) |
| space | O(n) | O(n) |

The worst case happens when keys arrive already sorted: every node goes right and the tree becomes a linked list. Self-balancing trees prevent this.

| Compared with | Better at | Worse at |
| --- | --- | --- |
| sorted array | insert and delete | cache use, O(log n) guarantee |
| hash table | order, ranges, nearest key | plain lookup |

## Implementation

```python
"""Binary search tree with distinct keys."""


class SearchNode:
    """A key with links to smaller keys (left) and larger keys (right)."""

    def __init__(self, key):
        """Create a leaf."""
        self.key = key
        self.left = None
        self.right = None


def contains(root, key):
    """Return whether key is in the tree."""
    node = root
    while node is not None and node.key != key:
        node = node.left if key < node.key else node.right
    return node is not None


def insert(node, key):
    """Insert key (ignored if present) and return the root of this subtree."""
    if node is None:
        return SearchNode(key)
    if key < node.key:
        node.left = insert(node.left, key)
    elif key > node.key:
        node.right = insert(node.right, key)
    return node


def delete(node, key):
    """Delete key if present and return the root of this subtree."""
    if node is None:
        return None
    if key < node.key:
        node.left = delete(node.left, key)
    elif key > node.key:
        node.right = delete(node.right, key)
    elif node.left is None or node.right is None:
        return node.left or node.right
    else:
        node.key = smallest_key(node.right)
        node.right = delete(node.right, node.key)
    return node


def smallest_key(node):
    """Return the smallest key of a non-empty subtree."""
    while node.left is not None:
        node = node.left
    return node.key


def in_order(node):
    """Yield the keys in sorted order."""
    if node is not None:
        yield from in_order(node.left)
        yield node.key
        yield from in_order(node.right)


def is_search_tree(node, low=float("-inf"), high=float("inf")):
    """Return whether every key lies strictly between the limits set by its ancestors."""
    if node is None:
        return True
    if not low < node.key < high:
        return False
    return is_search_tree(node.left, low, node.key) and is_search_tree(node.right, node.key, high)


root = None
for key in [50, 30, 70, 20, 40, 60, 80]:
    root = insert(root, key)
assert contains(root, 60) and not contains(root, 65)
root = delete(root, 50)
assert root.key == 60
root = delete(root, 20)
assert list(in_order(root)) == [30, 40, 60, 70, 80]
assert is_search_tree(root)
root.left.right.key = 65  # larger than its parent 30, but in the left subtree of 60
assert not is_search_tree(root)
```

## Variants

- **AVL tree**: strictly balanced, so lookups are fast.
- **Red-black tree**: looser balance and fewer rotations. Usual base of `std::map` and Java's `TreeMap`.
- **Splay tree**: moves accessed keys to the root; amortized O(log n).
- **Treap**: random priorities keep it balanced with high probability.
- **B-tree**: many keys per node, for disks and databases.
- **Order-statistics tree**: stores subtree sizes, so the k-th smallest is O(h).

## When to use / signals in a problem

- You need sorted order and frequent changes at the same time.
- Queries such as "smallest key at least x", or all keys in a range.
- "Validate", "k-th smallest" or "lowest common ancestor" in a search tree.

## Pitfalls

- Checking only direct children when validating. The last assertion above shows a tree where that check passes but the tree is wrong.
- Assuming O(log n) on sorted input. It is O(n) without balancing.
- Not deciding what to do with duplicates: ignore them, count them, or always send them to one side.
- Forgetting to reattach the returned subtree: `insert(node.left, key)` alone loses the new node.

## Notes

- Preorder alone is enough to rebuild a search tree, because sorting it gives the inorder.
- The number of different search trees on n distinct keys is the Catalan number: 5 for n = 3, 14 for n = 4.
- To check whether a search sequence is possible, keep a low and high limit. Every key must lie within them, and each step narrows one limit.
