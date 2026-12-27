---
slug: leetcode-0098-validate-binary-search-tree
kind: problem
title: "Validate Binary Search Tree"
summary: "Check whether a binary tree follows the ordering rule of a search tree."
source: leetcode
source_id: "98"
url: https://leetcode.com/problems/validate-binary-search-tree/
difficulty: Medium
uses: [binary-search-tree, binary-tree]
languages: [python]
tags: [trees, recursion]
status: unsolved
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Problem in my own words

A binary tree is a search tree if, for every node, all keys in its left subtree are smaller and all keys in its right subtree are larger. Decide whether a given tree is one.

## Constraints

Up to about 10^4 nodes. Check the judge page for the exact limits.

## Key observation

Comparing a node with its two children is not enough, because the rule is about whole subtrees. Every step down narrows the range of allowed keys, so pass that range along.

## Approaches

### Brute force

For each node, find the largest key on the left and the smallest on the right. O(n^2) time in the worst case.

### Optimal: recursion with limits

A left child gets the node's key as its upper limit, and a right child gets it as its lower limit. O(n) time, O(height) space. Checking that the in-order traversal rises also works.

## Solution

```python
import math


class TreeNode:
    """A node of a binary tree."""

    def __init__(self, key: int, left: "TreeNode | None" = None, right: "TreeNode | None" = None):
        self.key = key
        self.left = left
        self.right = right


def is_search_tree(node: TreeNode | None, low: float = -math.inf, high: float = math.inf) -> bool:
    """Return whether all keys lie strictly between low and high and are ordered."""
    if node is None:
        return True
    if not low < node.key < high:
        return False
    return is_search_tree(node.left, low, node.key) and is_search_tree(node.right, node.key, high)


assert is_search_tree(TreeNode(2, TreeNode(1), TreeNode(3)))
assert not is_search_tree(TreeNode(5, TreeNode(1), TreeNode(6, TreeNode(3), TreeNode(7))))
assert not is_search_tree(TreeNode(2, TreeNode(2)))
assert is_search_tree(None)
```

## Edge cases and pitfalls

- The tree 5 with right child 6, whose left child is 3, passes a check of direct children but is not a search tree.
- Equal keys are not allowed here.
- An empty tree is valid.
- A very deep tree can exceed Python's recursion limit.

## What this problem teaches

In tree recursion, information can flow downwards as parameters. The property of a `binary-search-tree` is global, not local.
