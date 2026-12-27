---
slug: leetcode-0141-linked-list-cycle
kind: problem
title: "Linked List Cycle"
summary: "Detect whether following a linked list leads around in a circle."
source: leetcode
source_id: "141"
url: https://leetcode.com/problems/linked-list-cycle/
difficulty: Easy
uses: [linked-list, two-pointers]
languages: [python]
tags: [linked-lists, two-pointers]
status: unsolved
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Problem in my own words

Given the head of a singly linked list, decide whether some node's link leads back to an earlier node, so that the list never ends.

## Constraints

Up to about 10^4 nodes; O(1) extra memory is the goal. Check the judge page for the exact limits.

## Key observation

Let one pointer move one step and another two steps. In a circle, the fast pointer gets one step closer to the slow one in each round, so it must meet it. Without a circle, it reaches the end.

## Approaches

### Brute force

Store every visited node in a set. O(n) time, O(n) space.

### Optimal: slow and fast pointer

Move both until they meet or the fast one reaches the end. O(n) time, O(1) space.

## Solution

```python
class ListNode:
    """A node of a singly linked list."""

    def __init__(self, value: int):
        self.value = value
        self.next: "ListNode | None" = None


def has_cycle(head: ListNode | None) -> bool:
    """Return whether the list that starts at head never ends."""
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
        if slow is fast:
            return True
    return False


nodes = [ListNode(value) for value in (3, 2, 0, -4)]
for node, following in zip(nodes, nodes[1:]):
    node.next = following
assert not has_cycle(nodes[0]) and not has_cycle(None)
nodes[-1].next = nodes[1]
assert has_cycle(nodes[0])
```

## Edge cases and pitfalls

- Check both the fast node and its successor before taking two steps.
- Compare nodes with `is`, not by value, because values can repeat.
- An empty list and a single node without a link have no cycle.

## What this problem teaches

Floyd's cycle detection. The same pair of `two-pointers` finds the middle of a `linked-list`.
