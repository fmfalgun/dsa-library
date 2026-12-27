---
slug: avl-tree
kind: concept
title: AVL tree
summary: A binary search tree that keeps the heights of both sides within one of each other, guaranteeing O(log n) operations.
type: data-structure
aliases: [height-balanced tree]
complexity:
  search: {time: "O(log n)", space: "O(1)"}
  insert: {time: "O(log n)", space: "O(log n)"}
  delete: {time: "O(log n)", space: "O(log n)"}
prerequisites: [binary-search-tree]
variant_of: binary-search-tree
tags: [trees, searching]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

A plain search tree can lean to one side until it is a linked list. An AVL tree checks its balance after every change. If one side becomes two levels deeper than the other, it rotates a few nodes to straighten up.

## How it works

**Balance factor** = height of left subtree minus height of right subtree. In an AVL tree it is always -1, 0 or 1. After an insert or delete, walk back up, update heights, and rotate where it becomes 2 or -2.

**Right rotation** lifts the left child. It keeps the sorted order, because B stays between x and y:

```text
      y                x
     / \              / \
    x   C    ->      A   y
   / \                  / \
  A   B                B   C
```

Left rotation is the mirror image.

**The four cases** at the lowest unbalanced node:

| Case | Shape | Fix |
| --- | --- | --- |
| LL | left side too deep, through its left child | rotate right |
| RR | right side too deep, through its right child | rotate left |
| LR | left side too deep, through its right child | rotate the left child left, then rotate right |
| RL | right side too deep, through its left child | rotate the right child right, then rotate left |

Inserting 10, 20, 30: at 10 the balance is -2 (RR), and a left rotation makes 20 the root with children 10 and 30. Inserting 30, 10, 20 is the LR case and ends with the same tree.

**Why the height is O(log n).** Let N(h) be the fewest nodes in an AVL tree of height h. It needs a root, one side of height h - 1 and another of at least h - 2:

```text
N(0) = 1,  N(1) = 2,  N(h) = 1 + N(h-1) + N(h-2)
```

This gives 1, 2, 4, 7, 12, 20, 33. It grows like the Fibonacci numbers, so the height is at most about 1.44 log2(n).

## Operations and complexity

| Operation | Time | Rotations |
| --- | --- | --- |
| search | O(log n) | none |
| insert | O(log n) | at most one single or double rotation |
| delete | O(log n) | up to O(log n), one per level |

Each node stores its height or balance factor.

| | AVL | Red-black |
| --- | --- | --- |
| maximum height | about 1.44 log2 n | about 2 log2 n |
| search | slightly faster | slightly slower |
| insert and delete | more balancing work | less balancing work |

## Implementation

```python
"""AVL tree insertion and deletion."""


class AvlNode:
    """A key, two children, and the height of this subtree in edges."""

    def __init__(self, key):
        """Create a leaf."""
        self.key = key
        self.left = None
        self.right = None
        self.height = 0


def height(node):
    """Return the height of a subtree; -1 when empty."""
    return -1 if node is None else node.height


def balance(node):
    """Return left height minus right height."""
    return height(node.left) - height(node.right)


def update_height(node):
    """Recompute the height from the children."""
    node.height = 1 + max(height(node.left), height(node.right))


def rotate_right(node):
    """Lift the left child over node and return it."""
    lifted = node.left
    node.left, lifted.right = lifted.right, node
    update_height(node)
    update_height(lifted)
    return lifted


def rotate_left(node):
    """Lift the right child over node and return it."""
    lifted = node.right
    node.right, lifted.left = lifted.left, node
    update_height(node)
    update_height(lifted)
    return lifted


def rebalance(node):
    """Restore the AVL rule at node and return the new root of its subtree."""
    update_height(node)
    if balance(node) > 1:
        if balance(node.left) < 0:
            node.left = rotate_left(node.left)
        return rotate_right(node)
    if balance(node) < -1:
        if balance(node.right) > 0:
            node.right = rotate_right(node.right)
        return rotate_left(node)
    return node


def insert(node, key):
    """Insert key (ignored if present) and return the root of this subtree."""
    if node is None:
        return AvlNode(key)
    if key < node.key:
        node.left = insert(node.left, key)
    elif key > node.key:
        node.right = insert(node.right, key)
    return rebalance(node)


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
        successor = node.right
        while successor.left is not None:
            successor = successor.left
        node.key = successor.key
        node.right = delete(node.right, successor.key)
    return rebalance(node)


def check(node, low=float("-inf"), high=float("inf")):
    """Assert order and balance everywhere; return the number of nodes."""
    if node is None:
        return 0
    assert low < node.key < high and abs(balance(node)) <= 1
    return 1 + check(node.left, low, node.key) + check(node.right, node.key, high)


for keys in ([10, 20, 30], [30, 20, 10], [30, 10, 20], [10, 30, 20]):  # RR, LL, LR, RL
    small = None
    for key in keys:
        small = insert(small, key)
    assert (small.key, small.left.key, small.right.key) == (20, 10, 30)

root = None
for key in range(1000):  # sorted input, the worst case for a plain search tree
    root = insert(root, key)
assert check(root) == 1000 and root.height <= 13
for key in range(0, 1000, 2):
    root = delete(root, key)
assert check(root) == 500
```

## Variants

- **Red-black tree**: a looser rule with fewer rotations.
- **Weight-balanced tree**: balances by subtree size instead of height.
- **Order-statistics AVL**: also stores subtree sizes, to find the k-th smallest.

## When to use / signals in a problem

- Many more searches than changes.
- A guaranteed O(log n) is needed together with sorted order.
- In practice, use the ordered map of your language, which is usually a red-black tree.

## Pitfalls

- Updating the lifted node's height before the lowered one. The lower one must come first.
- Choosing between a single and a double rotation by the inserted key. This fails for deletion. Use the child's balance.
- Not reattaching the root returned by a rotation.
- Stopping after one rotation on deletion. Higher nodes may also be unbalanced.

## Notes

For exams: the minimum number of nodes for heights 0 to 6 is 1, 2, 4, 7, 12, 20, 33. If height is counted in nodes instead of edges, everything shifts by one. Read the definition in the question.
