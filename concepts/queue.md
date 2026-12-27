---
slug: queue
kind: concept
title: Queue
summary: A collection where the first item added is the first removed, with O(1) enqueue and dequeue.
type: data-structure
aliases: [fifo, deque, circular queue, ring buffer]
complexity:
  enqueue: {time: "O(1)", space: "O(1)"}
  dequeue: {time: "O(1)", space: "O(1)"}
  peek: {time: "O(1)", space: "O(1)"}
  search: {time: "O(n)", space: "O(1)"}
prerequisites: [arrays]
related: [stack, linked-list, monotonic-deque]
tags: [stacks-queues]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

It is the line at a ticket counter. People join at the back and are served from the front: first in, first out (FIFO).

## How it works

- `enqueue(x)` adds at the rear.
- `dequeue()` removes and returns the front.

**Why a plain array is a poor queue.** Removing the front shifts every other item, which costs O(n). Moving a `front` index forward instead avoids the shift, but the space before it is wasted.

**Circular array.** Treat the array as a ring, so indices wrap around with the modulo operator. Keep `front` and `size`:

- the rear slot, where the next item goes, is `(front + size) % capacity`
- after a dequeue, `front = (front + 1) % capacity`

Trace with capacity 4:

| Operation | Slots 0 to 3 | front | size |
| --- | --- | --- | --- |
| enqueue A, B, C | A B C _ | 0 | 3 |
| dequeue gives A | _ B C _ | 1 | 2 |
| enqueue D | _ B C D | 1 | 3 |
| enqueue E, wraps round | E B C D | 1 | 4 |
| dequeue gives B | E _ C D | 2 | 3 |

**Telling full from empty.** If you store only `front` and `rear`, then `front == rear` could mean either. Three fixes: keep a size as above, keep a flag, or leave one slot unused. With an unused slot, the queue is empty when `front == rear` and full when `(rear + 1) % capacity == front`, so it holds at most capacity - 1 items.

## Operations and complexity

| Operation | Circular array | Linked list with tail | Python list |
| --- | --- | --- | --- |
| enqueue | O(1), amortized if it grows | O(1) | O(1) amortized |
| dequeue | O(1) | O(1) | O(n) with `pop(0)` |
| peek | O(1) | O(1) | O(1) |
| search | O(n) | O(n) | O(n) |

## Implementation

```python
"""Fixed-capacity queue on a circular array."""


class CircularQueue:
    """First-in, first-out collection that reuses freed slots."""

    def __init__(self, capacity):
        """Reserve the slots; capacity must be at least 1."""
        if capacity < 1:
            raise ValueError("capacity must be at least 1")
        self._slots = [None] * capacity
        self._front = 0
        self._size = 0

    def __len__(self):
        """Return the number of waiting items."""
        return self._size

    def is_full(self):
        """Return whether every slot is in use."""
        return self._size == len(self._slots)

    def enqueue(self, value):
        """Add value at the rear; raise OverflowError when full."""
        if self.is_full():
            raise OverflowError("queue is full")
        rear = (self._front + self._size) % len(self._slots)
        self._slots[rear] = value
        self._size += 1

    def dequeue(self):
        """Remove and return the front item; raise IndexError when empty."""
        if self._size == 0:
            raise IndexError("dequeue from an empty queue")
        value = self._slots[self._front]
        self._slots[self._front] = None  # let the object be garbage collected
        self._front = (self._front + 1) % len(self._slots)
        self._size -= 1
        return value


waiting = CircularQueue(4)
for name in "ABC":
    waiting.enqueue(name)
assert waiting.dequeue() == "A"
waiting.enqueue("D")
waiting.enqueue("E")  # wraps into slot 0
assert waiting.is_full()
assert [waiting.dequeue() for _ in range(4)] == ["B", "C", "D", "E"]
```

In real Python code, use `collections.deque`, with `append` and `popleft`. It is O(1) at both ends.

## Variants

- **Deque**: a double-ended queue that adds and removes at both ends in O(1). It can act as a stack or a queue.
- **Priority queue**: removes the smallest or largest item instead of the oldest. Usually a heap.
- **Monotonic deque**: keeps window maximums. See monotonic-deque.
- **Blocking queue**: makes a thread wait when it is empty or full. Python has `queue.Queue` for this.
- **Two-stack queue**: amortized O(1), useful when only stacks are available.

## When to use / signals in a problem

- "In order of arrival": print jobs, requests, task scheduling.
- Breadth-first search and level-by-level tree traversal.
- Passing work between a producer and a consumer.
- Shortest path where every step costs the same.
- Fixed-size history or network buffers: a ring buffer that overwrites the oldest item.

## Pitfalls

- `list.pop(0)` in Python makes BFS O(V^2) instead of O(V + E).
- Forgetting the modulo on one of the indices.
- Mixing conventions for `rear`: does it point to the last item or to the next free slot? Choose one.
- Mixing up full and empty when only two indices are stored.
- Resizing a circular array by copying slots as they are. Copy in queue order, starting from `front`.

## Notes

For exams: with `front` at the first item and `rear` at the next free slot, the number of items is `(rear - front + capacity) % capacity`. Check which convention the question uses before applying it.
