---
slug: linked-list
kind: concept
title: Linked list
summary: A sequence of nodes that each store a value and a link to the next node, giving O(1) insertion and removal at a known place.
type: data-structure
aliases: [singly linked list, doubly linked list, circular linked list]
complexity:
  access: {time: "O(n)", space: "O(1)"}
  search: {time: "O(n)", space: "O(1)"}
  insert-front: {time: "O(1)", space: "O(1)"}
  delete-front: {time: "O(1)", space: "O(1)"}
  insert-after-node: {time: "O(1)", space: "O(1)"}
  reverse: {time: "O(n)", space: "O(1)"}
prerequisites: [complexity-analysis]
related: [arrays, dynamic-array]
tags: [linked-lists]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

It works like a treasure hunt: each clue holds a value and tells you where the next clue is. The clues can be anywhere in memory. You cannot jump to clue 50, because you must follow the first 49. But adding a clue in the middle only changes one or two directions, and nothing has to move.

## How it works

A node holds `value` and `next`. The list keeps a `head`, which is empty (`None` or null) when the list has no nodes. The last node's `next` is also empty.

**Insert after node p.** The order matters:

```text
new.next = p.next      first keep the rest of the list
p.next = new           then link the new node in
```

Reversing these two lines loses the rest of the list.

**Delete the node after p.** Set `p.next = p.next.next`. In C or C++, save the removed node first so you can free it.

**Reverse in place.** Walk the list with three references: `previous`, `current` and the saved `following`. On 1 -> 2 -> 3:

| Step | previous | current | List built so far |
| --- | --- | --- | --- |
| start | none | 1 | empty |
| 1 | 1 | 2 | 1 |
| 2 | 2 | 3 | 2 -> 1 |
| 3 | 3 | none | 3 -> 2 -> 1 |

**Detect a cycle (Floyd).** Move `slow` by one and `fast` by two. If there is a cycle, fast gains one node per step on slow, so they must meet. If fast reaches the end, there is no cycle. To find where the cycle starts, move one reference back to the head and advance both by one: they meet at the start.

**Why that works.** Let the head be `a` nodes before the cycle, the meeting point `b` nodes into it, and the cycle length `c`. Fast walked twice as far as slow, so the difference, a + b, is a multiple of c. Walking `a` more steps from the meeting point therefore lands on the cycle start.

**Find the middle.** Use the same slow and fast references. When fast reaches the end, slow is at the middle.

## Operations and complexity

| Operation | Singly | Doubly | Note |
| --- | --- | --- | --- |
| read item i | O(n) | O(n) | must walk |
| search | O(n) | O(n) | |
| insert or delete at front | O(1) | O(1) | |
| insert at back | O(1) with a tail, else O(n) | O(1) with a tail | |
| delete at back | O(n) | O(1) with a tail | singly must find the previous node |
| insert after a given node | O(1) | O(1) | |
| delete a given node | O(n) | O(1) | doubly knows its previous node |
| extra space per item | 1 link | 2 links | |

## Implementation

```python
"""Singly linked list with the standard in-place operations."""


class Node:
    """One element: a value and a reference to the next node."""

    def __init__(self, value, next_node=None):
        """Store the value and the link."""
        self.value = value
        self.next = next_node


class LinkedList:
    """Singly linked list that keeps only its head."""

    def __init__(self, values=()):
        """Build the list so that it keeps the order of values."""
        self.head = None
        for value in reversed(list(values)):
            self.push_front(value)

    def __iter__(self):
        """Yield the values from head to tail."""
        node = self.head
        while node is not None:
            yield node.value
            node = node.next

    def push_front(self, value):
        """Insert value before the head in O(1)."""
        self.head = Node(value, self.head)

    def remove(self, target):
        """Remove the first node equal to target; return whether one was found."""
        sentinel = Node(None, self.head)  # makes deleting the head a normal case
        previous = sentinel
        while previous.next is not None and previous.next.value != target:
            previous = previous.next
        if previous.next is None:
            return False
        previous.next = previous.next.next
        self.head = sentinel.next
        return True

    def reverse(self):
        """Reverse the links in place."""
        previous, current = None, self.head
        while current is not None:
            following = current.next
            current.next = previous
            previous, current = current, following
        self.head = previous


def find_cycle_start(head):
    """Return the node where a cycle begins, or None if the list ends."""
    slow = fast = head
    while fast is not None and fast.next is not None:
        slow, fast = slow.next, fast.next.next
        if slow is fast:
            slow = head
            while slow is not fast:
                slow, fast = slow.next, fast.next
            return slow
    return None


numbers = LinkedList([1, 2, 3])
numbers.reverse()
assert list(numbers) == [3, 2, 1]
assert numbers.remove(3) and not numbers.remove(99)
assert list(numbers) == [2, 1]
assert find_cycle_start(numbers.head) is None
numbers.head.next.next = numbers.head.next  # the last node points to itself
assert find_cycle_start(numbers.head).value == 1
```

## Variants

- **Doubly linked**: each node also has `previous`. This is what `std::list` and Java's `LinkedList` use.
- **Circular**: the last node links to the first. Used for round-robin scheduling.
- **With sentinels**: dummy head and tail nodes remove the special cases at both ends.
- **Skip list**: extra levels of links give O(log n) expected search. Redis sorted sets use one.
- **Unrolled**: each node holds a small array, which is kinder to the CPU cache.
- **Intrusive**: the links live inside the data's own struct, as in the Linux kernel.

## When to use / signals in a problem

- Many insertions and removals next to a node you already hold.
- An LRU cache: a hash table finds the node, and a doubly linked list keeps the order.
- Problems that say "reverse", "merge two sorted lists", "middle", "cycle" or "k-th from the end". For the last one, keep two references k nodes apart.
- Prefer a dynamic array when you index often or mostly iterate.

## Pitfalls

- Losing the rest of the list by overwriting `next` before saving it.
- Forgetting the cases of an empty list, one node, or removing the head. A sentinel fixes most of them.
- Reading `fast.next.next` without first checking `fast` and `fast.next`.
- "O(1) insertion" does not include the O(n) walk to find the place.
- Slow in practice: nodes are scattered in memory, so iterating causes cache misses.
- In C and C++, reading a node after freeing it. Save `next` first.

## Notes

You cannot binary search a linked list in O(log n), because reaching the middle already costs O(n). Merge sort suits linked lists well: merging only changes links, so it needs no extra array.
