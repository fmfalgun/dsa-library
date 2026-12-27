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

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>
#include <stdbool.h>
#include <stdlib.h>

typedef struct Node {
    int value;
    struct Node *next;
} Node;

/* Inserts value before the head; the caller owns the list. Aborts when out of memory. */
void push_front(Node **head, int value) {
    Node *node = malloc(sizeof *node);
    if (node == NULL) abort();
    *node = (Node){value, *head};
    *head = node;
}

/* Removes the first node equal to target; returns whether one was found. */
bool remove_value(Node **head, int target) {
    Node **link = head; /* the link that points to the current node */
    while (*link != NULL && (*link)->value != target) link = &(*link)->next;
    if (*link == NULL) return false;
    Node *removed = *link;
    *link = removed->next;
    free(removed);
    return true;
}

/* Reverses the links in place. */
void reverse(Node **head) {
    Node *previous = NULL;
    for (Node *current = *head; current != NULL;) {
        Node *following = current->next;
        current->next = previous;
        previous = current;
        current = following;
    }
    *head = previous;
}

int main(void) {
    Node *head = NULL;
    for (int value = 3; value >= 1; value--) push_front(&head, value);
    reverse(&head); /* 3 2 1 */
    assert(head->value == 3 && head->next->value == 2);
    assert(remove_value(&head, 3) && !remove_value(&head, 99));
    assert(head->value == 2 && head->next->next == NULL);
    while (head != NULL) remove_value(&head, head->value);
    return 0;
}
```

### C++

```cpp
#include <cassert>
#include <memory>
#include <utility>
#include <vector>

struct Node {
    int value;
    std::unique_ptr<Node> next;
};

class LinkedList {
public:
    /// Inserts value before the head.
    void push_front(int value) {
        head_ = std::make_unique<Node>(Node{value, std::move(head_)});
    }

    /// Removes the first node equal to target; returns whether one was found.
    bool remove(int target) {
        auto* link = &head_;  // the pointer that owns the current node
        while (*link && (*link)->value != target) link = &(*link)->next;
        if (!*link) return false;
        *link = std::move((*link)->next);
        return true;
    }

    /// Reverses the links in place.
    void reverse() {
        std::unique_ptr<Node> previous;
        while (head_) {
            auto following = std::move(head_->next);
            head_->next = std::move(previous);
            previous = std::move(head_);
            head_ = std::move(following);
        }
        head_ = std::move(previous);
    }

    /// Returns the values from head to tail.
    std::vector<int> values() const {
        std::vector<int> result;
        for (auto* node = head_.get(); node; node = node->next.get()) result.push_back(node->value);
        return result;
    }

private:
    std::unique_ptr<Node> head_;
};

int main() {
    LinkedList list;
    for (int value : {3, 2, 1}) list.push_front(value);
    list.reverse();
    assert((list.values() == std::vector{3, 2, 1}));
    assert(list.remove(3) && !list.remove(99));
    assert((list.values() == std::vector{2, 1}));
}
```

### C# (.NET)

```csharp
var list = new SinglyLinkedList();
foreach (var value in new[] { 3, 2, 1 }) list.PushFront(value);
list.Reverse();
Check(list.Values().SequenceEqual([3, 2, 1]));
Check(list.Remove(3) && !list.Remove(99));
Check(list.Values().SequenceEqual([2, 1]));

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}

class SinglyLinkedList
{
    private class Node(int value, Node? next)
    {
        public int Value = value;
        public Node? Next = next;
    }

    private Node? head;

    // Inserts value before the head.
    public void PushFront(int value) => head = new Node(value, head);

    // Removes the first node equal to target; returns whether one was found.
    public bool Remove(int target)
    {
        var sentinel = new Node(0, head); // makes deleting the head a normal case
        var previous = sentinel;
        while (previous.Next != null && previous.Next.Value != target) previous = previous.Next;
        if (previous.Next == null) return false;
        previous.Next = previous.Next.Next;
        head = sentinel.Next;
        return true;
    }

    // Reverses the links in place.
    public void Reverse()
    {
        Node? previous = null;
        for (var current = head; current != null;)
        {
            var following = current.Next;
            current.Next = previous;
            (previous, current) = (current, following);
        }
        head = previous;
    }

    // Yields the values from head to tail.
    public IEnumerable<int> Values()
    {
        for (var node = head; node != null; node = node.Next) yield return node.Value;
    }
}
```

### Go

```go
package main

import (
	"fmt"
	"slices"
)

type node struct {
	value int
	next  *node
}

// linkedList is a singly linked list that keeps only its head.
type linkedList struct{ head *node }

// pushFront inserts value before the head.
func (list *linkedList) pushFront(value int) {
	list.head = &node{value, list.head}
}

// remove deletes the first node equal to target and reports whether one was found.
func (list *linkedList) remove(target int) bool {
	link := &list.head // the pointer that leads to the current node
	for *link != nil && (*link).value != target {
		link = &(*link).next
	}
	if *link == nil {
		return false
	}
	*link = (*link).next
	return true
}

// reverse turns the links round in place.
func (list *linkedList) reverse() {
	var previous *node
	for current := list.head; current != nil; {
		following := current.next
		current.next = previous
		previous, current = current, following
	}
	list.head = previous
}

// values returns the items from head to tail.
func (list *linkedList) values() []int {
	var result []int
	for current := list.head; current != nil; current = current.next {
		result = append(result, current.value)
	}
	return result
}

// check panics when a condition does not hold.
func check(condition bool) {
	if !condition {
		panic("check failed")
	}
}

func main() {
	var list linkedList
	for _, value := range []int{3, 2, 1} {
		list.pushFront(value)
	}
	list.reverse()
	check(slices.Equal(list.values(), []int{3, 2, 1}))
	check(list.remove(3) && !list.remove(99))
	check(slices.Equal(list.values(), []int{2, 1}))
	fmt.Println("ok")
}
```

### Java

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    /** One element: a value and a link to the next node. */
    private static class Node {
        int value;
        Node next;

        Node(int value, Node next) {
            this.value = value;
            this.next = next;
        }
    }

    private Node head;

    /** Inserts value before the head. */
    void pushFront(int value) {
        head = new Node(value, head);
    }

    /** Removes the first node equal to target; returns whether one was found. */
    boolean remove(int target) {
        Node sentinel = new Node(0, head); // makes deleting the head a normal case
        Node previous = sentinel;
        while (previous.next != null && previous.next.value != target) previous = previous.next;
        if (previous.next == null) return false;
        previous.next = previous.next.next;
        head = sentinel.next;
        return true;
    }

    /** Reverses the links in place. */
    void reverse() {
        Node previous = null;
        Node current = head;
        while (current != null) {
            Node following = current.next;
            current.next = previous;
            previous = current;
            current = following;
        }
        head = previous;
    }

    /** Returns the values from head to tail. */
    List<Integer> values() {
        List<Integer> result = new ArrayList<>();
        for (Node node = head; node != null; node = node.next) result.add(node.value);
        return result;
    }

    /** Throws when a condition does not hold. */
    static void check(boolean condition) {
        if (!condition) throw new AssertionError("check failed");
    }

    public static void main(String[] args) {
        Main list = new Main();
        for (int value : new int[] {3, 2, 1}) list.pushFront(value);
        list.reverse();
        check(list.values().equals(List.of(3, 2, 1)));
        check(list.remove(3) && !list.remove(99));
        check(list.values().equals(List.of(2, 1)));
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';

class LinkedList {
  head = null;

  /** Inserts value before the head. */
  pushFront(value) {
    this.head = { value, next: this.head };
  }

  /** Removes the first node equal to target; returns whether one was found. */
  remove(target) {
    const sentinel = { next: this.head }; // makes deleting the head a normal case
    let previous = sentinel;
    while (previous.next && previous.next.value !== target) previous = previous.next;
    if (!previous.next) return false;
    previous.next = previous.next.next;
    this.head = sentinel.next;
    return true;
  }

  /** Reverses the links in place. */
  reverse() {
    let previous = null;
    let current = this.head;
    while (current) {
      const following = current.next;
      current.next = previous;
      [previous, current] = [current, following];
    }
    this.head = previous;
  }

  /** Yields the values from head to tail, so the list works with for...of. */
  *[Symbol.iterator]() {
    for (let node = this.head; node; node = node.next) yield node.value;
  }
}

const list = new LinkedList();
for (const value of [3, 2, 1]) list.pushFront(value);
list.reverse();
assert.deepEqual([...list], [3, 2, 1]);
assert.ok(list.remove(3) && !list.remove(99));
assert.deepEqual([...list], [2, 1]);
```

### Rust

```rust
struct Node {
    value: i32,
    next: Option<Box<Node>>,
}

/// Singly linked list; each node owns the next one.
#[derive(Default)]
struct LinkedList {
    head: Option<Box<Node>>,
}

impl LinkedList {
    /// Inserts value before the head.
    fn push_front(&mut self, value: i32) {
        let next = self.head.take();
        self.head = Some(Box::new(Node { value, next }));
    }

    /// Reverses the links in place.
    fn reverse(&mut self) {
        let mut previous = None;
        let mut current = self.head.take();
        while let Some(mut node) = current {
            current = node.next.take();
            node.next = previous;
            previous = Some(node);
        }
        self.head = previous;
    }

    /// Removes the first node equal to target; returns whether one was found.
    fn remove(&mut self, target: i32) -> bool {
        let mut link = &mut self.head;
        while link.as_ref().is_some_and(|node| node.value != target) {
            link = &mut link.as_mut().unwrap().next;
        }
        match link.take() {
            Some(node) => {
                *link = node.next;
                true
            }
            None => false,
        }
    }

    /// Returns the values from head to tail.
    fn values(&self) -> Vec<i32> {
        let mut result = Vec::new();
        let mut current = &self.head;
        while let Some(node) = current {
            result.push(node.value);
            current = &node.next;
        }
        result
    }
}

fn main() {
    let mut list = LinkedList::default();
    for value in [3, 2, 1] {
        list.push_front(value);
    }
    list.reverse();
    assert_eq!(list.values(), [3, 2, 1]);
    assert!(list.remove(3) && !list.remove(99));
    assert_eq!(list.values(), [2, 1]);
}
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
