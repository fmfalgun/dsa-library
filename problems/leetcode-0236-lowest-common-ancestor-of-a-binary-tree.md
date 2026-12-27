---
slug: leetcode-0236-lowest-common-ancestor-of-a-binary-tree
kind: problem
title: "Lowest Common Ancestor of a Binary Tree"
summary: "Find the deepest node that has two given nodes below it or is one of them."
source: leetcode
source_id: "236"
url: https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree/
difficulty: Medium
uses: [binary-tree, depth-first-search]
languages: [python]
tags: [trees, recursion]
status: unsolved
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Problem in my own words

Given a binary tree without any ordering and two of its nodes, return the lowest node whose subtree contains both. A node counts as part of its own subtree.

## Constraints

Up to about 10^5 nodes; both nodes are in the tree. Check the judge page for the exact limits.

## Key observation

Ask both subtrees whether they contain one of the two nodes. If both say yes, the paths split here, so this node is the answer. If only one says yes, its answer is passed up.

## Approaches

### Brute force

Store the path from the root to each node and compare the paths. O(n) time, but O(n) extra space and two searches.

### Optimal: one recursive search

Return the node itself if it is one of the two, otherwise combine the answers of both sides. O(n) time, O(height) space.

## Solution

```python
class TreeNode:
    """A node of a binary tree."""

    def __init__(self, key: int, left: "TreeNode | None" = None, right: "TreeNode | None" = None):
        self.key = key
        self.left = left
        self.right = right


def common_ancestor(node: TreeNode | None, first: TreeNode, second: TreeNode) -> TreeNode | None:
    """Return the lowest node with both below it, or whichever of the two is in this subtree."""
    if node is None or node is first or node is second:
        return node
    left = common_ancestor(node.left, first, second)
    right = common_ancestor(node.right, first, second)
    if left and right:
        return node
    return left or right


four = TreeNode(4)
two = TreeNode(2, TreeNode(7), four)
six = TreeNode(6)
five = TreeNode(5, six, two)
one = TreeNode(1)
root = TreeNode(3, five, one)
assert common_ancestor(root, five, one) is root
assert common_ancestor(root, five, four) is five
assert common_ancestor(root, six, four) is five
```

## Edge cases and pitfalls

- One node can be the ancestor of the other; then it is the answer itself.
- Compare nodes with `is`, not by key.
- The method relies on both nodes being in the tree.
- In a `binary-search-tree`, comparing keys is enough and takes O(height).

## What this problem teaches

In tree recursion, answers can flow upwards. One return value can mean "found one", "found the answer" or "nothing here".
