---
slug: leetcode-0023-merge-k-sorted-lists
kind: problem
title: "Merge k Sorted Lists"
summary: "Merge several sorted linked lists into one sorted list."
source: leetcode
source_id: "23"
url: https://leetcode.com/problems/merge-k-sorted-lists/
difficulty: Hard
uses: [heap, linked-list, divide-and-conquer]
similar: [leetcode-0021-merge-two-sorted-lists]
languages: [python]
tags: [linked-lists, heaps]
status: unsolved
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Problem in my own words

Given k sorted singly linked lists, join all nodes into one sorted list and return its head.

## Constraints

Up to about 10^4 lists with about 10^4 nodes in total. Check the judge page for the exact limits.

## Key observation

The next node is always the smallest of the k front nodes. A heap with these fronts finds it in O(log k) instead of O(k).

## Approaches

### Brute force

Compare all k fronts for each node. O(n * k) time for n nodes in total.

### Optimal: heap of front nodes

Take the smallest front, attach it and push its successor. O(n log k) time, O(k) space. Merging the lists in pairs, round by round, is just as fast and needs no heap.

## Solution

```python
import heapq


class ListNode:
    """A node of a singly linked list."""

    def __init__(self, value: int, next_node: "ListNode | None" = None):
        self.value = value
        self.next = next_node


def merge_lists(heads: list[ListNode | None]) -> ListNode | None:
    """Merge sorted lists by relinking their nodes and return the new head."""
    fronts = [(head.value, number, head) for number, head in enumerate(heads) if head]
    heapq.heapify(fronts)
    dummy = last = ListNode(0)
    while fronts:
        _, number, node = heapq.heappop(fronts)
        last.next = last = node
        if node.next:
            heapq.heappush(fronts, (node.next.value, number, node.next))
    return dummy.next


node = merge_lists([ListNode(1, ListNode(4)), None, ListNode(1, ListNode(3)), ListNode(2)])
values = []
while node:
    values.append(node.value)
    node = node.next
assert values == [1, 1, 2, 3, 4]
assert merge_lists([]) is None and merge_lists([None]) is None
```

## Edge cases and pitfalls

- Some lists, or all of them, can be empty.
- Python cannot compare nodes, so put the list's number between value and node to decide ties.
- Merging one list after another takes O(n * k), because early nodes are visited again and again.

## What this problem teaches

A `heap` merges many sorted sources. External sorting merges sorted files on disk in the same way.
