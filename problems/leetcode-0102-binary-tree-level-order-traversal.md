---
slug: leetcode-0102-binary-tree-level-order-traversal
kind: problem
title: "Binary Tree Level Order Traversal"
summary: "Return the values of a binary tree level by level, from left to right."
source: leetcode
source_id: "102"
url: https://leetcode.com/problems/binary-tree-level-order-traversal/
difficulty: Medium
uses: [breadth-first-search, binary-tree, queue]
languages: [python]
tags: [trees, stacks-queues]
status: unsolved
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Problem in my own words

Given the root of a binary tree, return a list of lists: the root's value, then the values of its children, then of their children, and so on.

## Constraints

Up to about 2000 nodes. Check the judge page for the exact limits.

## Key observation

A queue visits the nodes in order of their depth. If the whole queue is handled as one round, each round is exactly one level.

## Approaches

### Brute force

Compute the height and collect each depth with its own traversal. O(n * height) time.

### Optimal: breadth-first search in rounds

Keep a list with the nodes of the current level and build the next level from their children. O(n) time, O(width) space.

## Solution

```python
class TreeNode:
    """A node of a binary tree."""

    def __init__(self, key: int, left: "TreeNode | None" = None, right: "TreeNode | None" = None):
        self.key = key
        self.left = left
        self.right = right


def level_order(root: TreeNode | None) -> list[list[int]]:
    """Return the keys of each level from left to right."""
    levels = []
    current = [root] if root else []
    while current:
        levels.append([node.key for node in current])
        current = [child for node in current for child in (node.left, node.right) if child]
    return levels


tree = TreeNode(3, TreeNode(9), TreeNode(20, TreeNode(15), TreeNode(7)))
assert level_order(tree) == [[3], [9, 20], [15, 7]]
assert level_order(None) == []
```

## Edge cases and pitfalls

- An empty tree gives an empty list, not a list with an empty level.
- When using one queue, read its length before the round, because it grows during the round.
- In Python, `pop(0)` on a list is O(n); use a deque.

## What this problem teaches

`breadth-first-search` in rounds gives the distance from the start for free. The same idea finds shortest paths in graphs without weights.
