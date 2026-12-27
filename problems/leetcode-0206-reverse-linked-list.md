---
slug: leetcode-0206-reverse-linked-list
kind: problem
title: "Reverse Linked List"
summary: "Reverse a singly linked list in place."
source: leetcode
source_id: "206"
url: https://leetcode.com/problems/reverse-linked-list/
difficulty: Easy
uses: [linked-list]
languages: [python]
tags: [linked-lists]
status: unsolved
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Problem in my own words

Given the head of a singly linked list, turn all links around and return the new head, which is the old last node.

## Constraints

Up to about 5000 nodes. Check the judge page for the exact limits.

## Key observation

Each node only has to point to the node before it. Changing the link loses the way forward, so the next node must be remembered first.

## Approaches

### Brute force

Copy the values to an array and build a new list from the back. O(n) time, O(n) space.

### Optimal: three pointers

Walk through the list with the previous node, the current node and the next one. O(n) time, O(1) space. The recursive version is short but needs O(n) stack space.

## Solution

```python
class ListNode:
    """A node of a singly linked list."""

    def __init__(self, value: int, next_node: "ListNode | None" = None):
        self.value = value
        self.next = next_node


def reverse(head: ListNode | None) -> ListNode | None:
    """Turn all links around and return the new head."""
    previous = None
    current = head
    while current:
        following = current.next
        current.next = previous
        previous, current = current, following
    return previous


node = reverse(ListNode(1, ListNode(2, ListNode(3))))
assert (node.value, node.next.value, node.next.next.value, node.next.next.next) == (3, 2, 1, None)
assert reverse(None) is None
```

## Edge cases and pitfalls

- The old head must end up pointing to nothing, or the list becomes a circle.
- Empty lists and single nodes need no special case.
- Return the previous node: at the end, the current one is empty.

## What this problem teaches

The basic pointer exercise for a `linked-list`. Reversing a part is a building block for harder tasks, such as checking for palindromes.
