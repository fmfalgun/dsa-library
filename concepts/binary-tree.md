---
slug: binary-tree
kind: concept
title: Binary tree and traversals
summary: A hierarchy where each node has at most two children, with preorder, inorder, postorder and level-order traversals.
type: data-structure
aliases: [tree traversal, binary tree, inorder traversal, preorder traversal, postorder traversal, level-order traversal]
complexity:
  traverse: {time: "O(n)", space: "O(h)"}
  search: {time: "O(n)", space: "O(h)"}
  height: {time: "O(n)", space: "O(h)"}
prerequisites: [recursion, linked-list, queue]
tags: [trees, recursion]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

A family tree where every person has at most two children, called left and right. Each child is the root of its own smaller tree. That is why almost every tree function is a short recursion: solve the left side, solve the right side, combine.

## How it works

A node holds a value, a `left` link and a `right` link. An empty tree is `None`.

| Term | Meaning |
| --- | --- |
| root | the only node without a parent |
| leaf | a node without children |
| depth of a node | edges from the root to it |
| height of a tree | edges on the longest path from root to leaf; an empty tree has height -1 |

Some books count nodes instead of edges, which makes every height one larger. Check the convention.

**The four traversals**, on this tree:

```text
        1
       / \
      2   3
     / \
    4   5
```

| Traversal | Order of work | Result |
| --- | --- | --- |
| preorder | node, left, right | 1 2 4 5 3 |
| inorder | left, node, right | 4 2 5 1 3 |
| postorder | left, right, node | 4 5 2 3 1 |
| level order | row by row, using a queue | 1 2 3 4 5 |

**Rebuilding a tree.** Inorder plus preorder (or postorder) fixes the tree when values are distinct. The first preorder value is the root; find it in the inorder list, and everything left of it is the left subtree. Preorder plus postorder is not enough in general: a node with one child looks the same whether it is a left or right child.

**Kinds of binary tree**

| Kind | Rule |
| --- | --- |
| full | every node has 0 or 2 children |
| complete | all levels full except perhaps the last, which fills from the left |
| perfect | all leaves on the same level and every other node has 2 children |
| balanced | height stays O(log n) |
| degenerate | every node has one child, so it is a linked list |

## Operations and complexity

h is the height: about log2(n) when balanced, n - 1 when degenerate.

| Operation | Time | Extra space |
| --- | --- | --- |
| any traversal | O(n) | O(h) for the stack; level order O(w), w = widest level |
| search in an unordered tree | O(n) | O(h) |
| count, height, sum | O(n) | O(h) |

**Useful facts**

- Level d has at most 2^d nodes.
- A tree of height h has at least h + 1 and at most 2^(h + 1) - 1 nodes.
- A tree with n nodes has n - 1 edges, and n + 1 empty links.
- With L leaves and T nodes that have two children, L = T + 1.
- The number of different shapes with n nodes is the Catalan number C(2n, n) / (n + 1): 1, 2, 5, 14, 42 for n = 1 to 5.

## Implementation

```python
"""Binary tree traversals, height, and rebuilding from two traversals."""

from collections import deque


class TreeNode:
    """A value with optional left and right children."""

    def __init__(self, value, left=None, right=None):
        """Store the value and both links."""
        self.value = value
        self.left = left
        self.right = right


def preorder(node):
    """Return values in node, left, right order."""
    return [] if node is None else [node.value] + preorder(node.left) + preorder(node.right)


def inorder(root):
    """Return values in left, node, right order, using an explicit stack."""
    values, waiting, node = [], [], root
    while waiting or node is not None:
        while node is not None:
            waiting.append(node)
            node = node.left
        node = waiting.pop()
        values.append(node.value)
        node = node.right
    return values


def postorder(node):
    """Return values in left, right, node order."""
    return [] if node is None else postorder(node.left) + postorder(node.right) + [node.value]


def level_order(root):
    """Return a list of levels, each a list of values from left to right."""
    levels = []
    waiting = deque([root] if root is not None else [])
    while waiting:
        levels.append([node.value for node in waiting])
        for _ in range(len(waiting)):
            node = waiting.popleft()
            waiting.extend(child for child in (node.left, node.right) if child is not None)
    return levels


def height(node):
    """Return the number of edges on the longest downward path; -1 for an empty tree."""
    return -1 if node is None else 1 + max(height(node.left), height(node.right))


def rebuild(preorder_values, inorder_values):
    """Return the tree with these traversals; values must be distinct."""
    if not preorder_values:
        return None
    root_value = preorder_values[0]
    split = inorder_values.index(root_value)
    left = rebuild(preorder_values[1 : split + 1], inorder_values[:split])
    right = rebuild(preorder_values[split + 1 :], inorder_values[split + 1 :])
    return TreeNode(root_value, left, right)


root = TreeNode(1, TreeNode(2, TreeNode(4), TreeNode(5)), TreeNode(3))
assert preorder(root) == [1, 2, 4, 5, 3]
assert inorder(root) == [4, 2, 5, 1, 3]
assert postorder(root) == [4, 5, 2, 3, 1]
assert level_order(root) == [[1], [2, 3], [4, 5]]
assert height(root) == 2 and height(None) == -1
assert postorder(rebuild([1, 2, 4, 5, 3], [4, 2, 5, 1, 3])) == [4, 5, 2, 3, 1]
```

The recursive versions join lists for clarity. That copying makes them O(n * h), so append to one shared list when speed matters, as `inorder` does. `rebuild` is O(n^2) in the worst case; a dictionary from value to inorder index, with index ranges instead of slices, makes it O(n).

## Variants

- **Binary search tree**: ordered, so search follows one path.
- **AVL and red-black trees**: search trees that keep themselves balanced.
- **Heap**: a complete tree stored in an array.
- **Expression tree**: operators inside, operands at the leaves. Its postorder is postfix notation.
- **Threaded tree**: uses the empty links to point to the inorder successor.
- **N-ary tree and trie**: more than two children per node.

## When to use / signals in a problem

| Need | Traversal |
| --- | --- |
| copy or save a tree | preorder |
| sorted values from a search tree | inorder |
| delete a tree, or compute sizes and heights | postorder |
| shortest depth, or anything per level | level order |

## Pitfalls

- Forgetting the empty-tree case.
- Recursion depth on a degenerate tree: about 1,000 nodes is enough to break default Python.
- Minimum depth is not `1 + min(left, right)` when one child is missing. A missing child is not a leaf.
- Mixing up edge-based and node-based height.

## Notes

Morris traversal does an inorder walk in O(1) extra space by temporarily linking each node's inorder predecessor back to it, then restoring the tree.
