---
slug: red-black-tree
kind: concept
title: Red-black tree
summary: A binary search tree that colours nodes red or black and follows simple colour rules to keep its height O(log n).
type: data-structure
aliases: [symmetric binary b-tree]
complexity:
  search: {time: "O(log n)", space: "O(1)"}
  insert: {time: "O(log n)", space: "O(1)"}
  delete: {time: "O(log n)", space: "O(1)"}
prerequisites: [binary-search-tree]
related: [avl-tree]
variant_of: binary-search-tree
tags: [trees, searching]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

An AVL tree is strict about balance, so it rotates often. A red-black tree accepts being a bit uneven: the longest path may be up to twice the shortest. In return, changes need very few rotations.

## How it works

**The rules**

1. Every node is red or black.
2. The root is black.
3. Empty links count as black leaves.
4. A red node has only black children.
5. From any node, every path down to an empty link passes the same number of black nodes. This number is the **black height**.

**Why the height is O(log n).** By rule 5, all paths have the same number of black nodes. By rule 4, red nodes can at most alternate with black ones. So the longest path is at most twice the shortest. With black height b the tree has at least 2^b - 1 nodes, which gives height <= 2 log2(n + 1).

**Insert.** Add the key as in a plain search tree and colour it red. Red never breaks rule 5. It can only break rule 4, when the parent is red too. Then the grandparent is black, and the uncle decides:

| Case | Situation | Fix |
| --- | --- | --- |
| 1 | uncle is red | colour parent and uncle black and the grandparent red, then continue from the grandparent |
| 2 | uncle is black, node is an inner grandchild | rotate at the parent, which turns it into case 3 |
| 3 | uncle is black, node is an outer grandchild | colour the parent black and the grandparent red, then rotate at the grandparent; done |

At the end, colour the root black.

Inserting 10, 20, 30: 30 is red under red 20, and the uncle (empty) is black. Case 3 makes 20 a black root with red children 10 and 30. Inserting 40 then meets a red uncle, so case 1 recolours 10 and 30 to black.

**Delete.** Remove the node as in a plain search tree. Removing a red node breaks nothing. Removing a black one leaves a path that is one black short. This is repaired by recolouring and at most three rotations, depending on the colour of the sibling and its children.

**Connection to 2-3-4 trees.** Merge every red node into its black parent. The result is a B-tree with 1 to 3 keys per node and all leaves on one level. Case 1 is splitting a full node.

## Operations and complexity

| Operation | Time | Rotations |
| --- | --- | --- |
| search | O(log n) | 0 |
| insert | O(log n) | at most 2 |
| delete | O(log n) | at most 3 |

Colour changes may travel up to the root, but they take amortized O(1) per operation. Each node needs one extra bit.

## Implementation

Insertion, with a function that checks all rules:

```python
"""Red-black tree insertion with parent links."""

RED, BLACK = "red", "black"


class ColourNode:
    """A key with a colour, a parent, and children indexed by side: 0 left, 1 right."""

    def __init__(self, key, parent=None):
        """Create a red leaf."""
        self.key = key
        self.colour = RED
        self.parent = parent
        self.children = [None, None]

    def side(self):
        """Return 0 if this node is a left child and 1 if it is a right child."""
        return int(self.parent.children[1] is self)


class RedBlackTree:
    """Ordered set of keys."""

    def __init__(self):
        """Start empty."""
        self.root = None

    def insert(self, key):
        """Add key; return False if it was already present."""
        parent, node = None, self.root
        while node is not None:
            if key == node.key:
                return False
            parent, node = node, node.children[int(key > node.key)]
        added = ColourNode(key, parent)
        if parent is None:
            self.root = added
        else:
            parent.children[int(key > parent.key)] = added
        self._repair(added)
        return True

    def _repair(self, node):
        """Fix a red node under a red parent, moving upwards when needed."""
        while node.parent is not None and node.parent.colour == RED:
            parent, grandparent = node.parent, node.parent.parent
            side = parent.side()
            uncle = grandparent.children[1 - side]
            if uncle is not None and uncle.colour == RED:  # case 1
                parent.colour = uncle.colour = BLACK
                grandparent.colour = RED
                node = grandparent
                continue
            if node.side() != side:  # case 2
                self._rotate(parent, side)
                parent = node
            parent.colour, grandparent.colour = BLACK, RED  # case 3
            self._rotate(grandparent, 1 - side)
            break
        self.root.colour = BLACK

    def _rotate(self, node, side):
        """Move node down to the given side and lift its child from the other side."""
        lifted = node.children[1 - side]
        inner = lifted.children[side]
        node.children[1 - side] = inner
        if inner is not None:
            inner.parent = node
        lifted.parent = node.parent
        if node.parent is None:
            self.root = lifted
        else:
            node.parent.children[node.side()] = lifted
        lifted.children[side] = node
        node.parent = lifted


def black_height(node):
    """Assert the colour rules below node and return its black height."""
    if node is None:
        return 1
    left, right = (black_height(child) for child in node.children)
    assert left == right
    if node.colour == RED:
        assert all(child is None or child.colour == BLACK for child in node.children)
    return left + int(node.colour == BLACK)


def in_order(node):
    """Yield the keys in sorted order."""
    if node is not None:
        yield from in_order(node.children[0])
        yield node.key
        yield from in_order(node.children[1])


tree = RedBlackTree()
for key in (10, 20, 30, 40):
    tree.insert(key)
assert tree.root.key == 20 and [child.colour for child in tree.root.children] == [BLACK, BLACK]

mixed = RedBlackTree()
for index in range(1000):
    assert mixed.insert(index * 37 % 1000)  # visits 0 .. 999 in a scattered order
assert not mixed.insert(5)
assert mixed.root.colour == BLACK and black_height(mixed.root) > 0
assert list(in_order(mixed.root)) == list(range(1000))
```

Deletion is much longer. For real use, take a tested library: Python has no built-in sorted map, but the `sortedcontainers` package provides one.

## Variants

- **Left-leaning red-black tree**: red links only to the left, which makes the code shorter.
- **AA tree**: red nodes only on the right side.
- **2-3-4 tree and B-tree**: the same idea with several keys per node.

| Where | Use |
| --- | --- |
| C++ | common implementations of `std::map` and `std::set` |
| Java | `TreeMap`, `TreeSet`, and long chains in `HashMap` |
| Linux kernel | `rbtree`, used among others by schedulers and memory management |

## When to use / signals in a problem

- An ordered map or set with frequent inserts and deletes.
- Range queries, or the nearest smaller or larger key.
- With far more reads than writes, an AVL tree is slightly better. On disk, use a B-tree.

## Pitfalls

- Colouring the new node black, which breaks rule 5 everywhere above it.
- Forgetting that an empty uncle counts as black.
- Not fixing the parent links during rotation.
- Forgetting to colour the root black at the end.
- Counting black height differently: some books leave out the node itself or the empty leaves.

## Notes

For exams: every AVL tree can be coloured to be a valid red-black tree, but not every red-black tree is an AVL tree. In a tree with black height b (not counting the empty leaves), there are between 2^b - 1 and 2^(2b) - 1 nodes.
