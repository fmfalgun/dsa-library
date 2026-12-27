---
slug: leetcode-0021-merge-two-sorted-lists
kind: problem
title: "Merge Two Sorted Lists"
summary: "Merge two sorted linked lists into one sorted list by relinking their nodes."
source: leetcode
source_id: "21"
url: https://leetcode.com/problems/merge-two-sorted-lists/
difficulty: Easy
uses: [linked-list, merge-sort]
languages: [python]
tags: [linked-lists]
status: unsolved
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Problem in my own words

Given the heads of two sorted singly linked lists, join all their nodes into one sorted list and return its head.

## Constraints

Up to about 50 nodes per list, and either list may be empty. Check the judge page for the exact limits.

## Key observation

The smallest remaining item is always at the front of one of the two lists. So compare the two fronts, take the smaller one and repeat.

## Approaches

### Brute force

Copy all values to an array, sort it and build a new list. O((n + m) log(n + m)) time, O(n + m) space.

### Optimal: merge with a dummy node

A dummy node stands before the result, so the first item needs no special case. At the end, attach whatever is left. O(n + m) time, O(1) extra space.

## Solution

```python
class ListNode:
    """A node of a singly linked list."""

    def __init__(self, value: int, next_node: "ListNode | None" = None):
        self.value = value
        self.next = next_node


def merge(first: ListNode | None, second: ListNode | None) -> ListNode | None:
    """Merge two sorted lists in place and return the new head."""
    dummy = last = ListNode(0)
    while first and second:
        if first.value <= second.value:
            last.next, first = first, first.next
        else:
            last.next, second = second, second.next
        last = last.next
    last.next = first or second
    return dummy.next


def build(values: list[int]) -> ListNode | None:
    """Return a linked list with the given values."""
    head = None
    for value in reversed(values):
        head = ListNode(value, head)
    return head


def to_values(node: ListNode | None) -> list[int]:
    """Return the values of a linked list."""
    values = []
    while node:
        values.append(node.value)
        node = node.next
    return values


assert to_values(merge(build([1, 2, 4]), build([1, 3, 4]))) == [1, 1, 2, 3, 4, 4]
assert to_values(merge(build([]), build([5]))) == [5]
assert merge(None, None) is None
```

## Edge cases and pitfalls

- Either or both lists can be empty.
- Without the dummy node, choosing the first head needs extra code.
- Attach the rest in one step; copying it node by node is not needed.

## What this problem teaches

The dummy node is a standard trick for `linked-list` problems, and this merge is the core step of `merge-sort`.
