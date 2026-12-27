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

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>
#include <stdbool.h>
#include <stddef.h>

enum { CAPACITY = 4 };

typedef struct {
    char slots[CAPACITY];
    size_t front, size;
} Queue;

/* Adds value at the rear; returns false when the queue is full. */
bool enqueue(Queue *queue, char value) {
    if (queue->size == CAPACITY) return false;
    queue->slots[(queue->front + queue->size) % CAPACITY] = value;
    queue->size++;
    return true;
}

/* Removes the front item into *value; returns false when the queue is empty. */
bool dequeue(Queue *queue, char *value) {
    if (queue->size == 0) return false;
    *value = queue->slots[queue->front];
    queue->front = (queue->front + 1) % CAPACITY;
    queue->size--;
    return true;
}

int main(void) {
    Queue waiting = {0};
    char served;
    for (char name = 'A'; name <= 'C'; name++) assert(enqueue(&waiting, name));
    assert(dequeue(&waiting, &served) && served == 'A');
    assert(enqueue(&waiting, 'D') && enqueue(&waiting, 'E')); /* E wraps into slot 0 */
    assert(!enqueue(&waiting, 'F'));
    for (char name = 'B'; name <= 'E'; name++) assert(dequeue(&waiting, &served) && served == name);
    assert(!dequeue(&waiting, &served));
    return 0;
}
```

### C++

```cpp
#include <array>
#include <cassert>
#include <cstddef>
#include <optional>

/// Fixed-capacity queue on a circular array. In real code, use std::queue.
template <typename T, std::size_t Capacity>
class CircularQueue {
public:
    /// Adds value at the rear; returns false when full.
    bool enqueue(T value) {
        if (size_ == Capacity) return false;
        slots_[(front_ + size_) % Capacity] = value;
        ++size_;
        return true;
    }

    /// Removes and returns the front item, or nothing when empty.
    std::optional<T> dequeue() {
        if (size_ == 0) return std::nullopt;
        T value = slots_[front_];
        front_ = (front_ + 1) % Capacity;
        --size_;
        return value;
    }

private:
    std::array<T, Capacity> slots_{};
    std::size_t front_ = 0, size_ = 0;
};

int main() {
    CircularQueue<char, 4> waiting;
    for (char name : {'A', 'B', 'C'}) assert(waiting.enqueue(name));
    assert(waiting.dequeue() == 'A');
    assert(waiting.enqueue('D') && waiting.enqueue('E'));  // E wraps into slot 0
    assert(!waiting.enqueue('F'));
    for (char name : {'B', 'C', 'D', 'E'}) assert(waiting.dequeue() == name);
    assert(!waiting.dequeue());
}
```

### C# (.NET)

```csharp
var waiting = new CircularQueue<char>(4);
foreach (var name in "ABC") Check(waiting.TryEnqueue(name));
Check(waiting.TryDequeue(out var served) && served == 'A');
Check(waiting.TryEnqueue('D') && waiting.TryEnqueue('E')); // E wraps into slot 0
Check(!waiting.TryEnqueue('F'));
foreach (var name in "BCDE") Check(waiting.TryDequeue(out served) && served == name);
Check(!waiting.TryDequeue(out _));

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}

// Fixed-capacity queue on a circular array. In real code, use Queue<T>.
class CircularQueue<T>(int capacity)
{
    private readonly T[] slots = new T[capacity];
    private int front, size;

    // Adds value at the rear; returns false when full.
    public bool TryEnqueue(T value)
    {
        if (size == slots.Length) return false;
        slots[(front + size) % slots.Length] = value;
        size++;
        return true;
    }

    // Removes the front item; returns false when empty.
    public bool TryDequeue(out T? value)
    {
        value = default;
        if (size == 0) return false;
        value = slots[front];
        front = (front + 1) % slots.Length;
        size--;
        return true;
    }
}
```

### Go

```go
package main

// circularQueue is a fixed-capacity queue. Between goroutines, use a buffered channel.
type circularQueue[T any] struct {
	slots       []T
	front, size int
}

// newQueue returns an empty queue with room for capacity items.
func newQueue[T any](capacity int) *circularQueue[T] {
	return &circularQueue[T]{slots: make([]T, capacity)}
}

// enqueue adds value at the rear and reports false when the queue is full.
func (q *circularQueue[T]) enqueue(value T) bool {
	if q.size == len(q.slots) {
		return false
	}
	q.slots[(q.front+q.size)%len(q.slots)] = value
	q.size++
	return true
}

// dequeue removes the front item; ok is false when the queue is empty.
func (q *circularQueue[T]) dequeue() (value T, ok bool) {
	if q.size == 0 {
		return value, false
	}
	value = q.slots[q.front]
	q.front = (q.front + 1) % len(q.slots)
	q.size--
	return value, true
}

// check panics when a condition does not hold.
func check(condition bool) {
	if !condition {
		panic("check failed")
	}
}

func main() {
	waiting := newQueue[rune](4)
	for _, name := range "ABC" {
		check(waiting.enqueue(name))
	}
	served, _ := waiting.dequeue()
	check(served == 'A')
	check(waiting.enqueue('D') && waiting.enqueue('E')) // E wraps into slot 0
	check(!waiting.enqueue('F'))
	for _, name := range "BCDE" {
		served, ok := waiting.dequeue()
		check(ok && served == name)
	}
}
```

### Java

```java
import java.util.NoSuchElementException;

public class Main {
    private final char[] slots;
    private int front;
    private int size;

    /** Creates a queue with room for capacity items. */
    Main(int capacity) {
        slots = new char[capacity];
    }

    /** Adds value at the rear; throws when full. */
    void enqueue(char value) {
        if (size == slots.length) throw new IllegalStateException("queue is full");
        slots[(front + size) % slots.length] = value;
        size++;
    }

    /** Removes and returns the front item; throws when empty. */
    char dequeue() {
        if (size == 0) throw new NoSuchElementException("queue is empty");
        char value = slots[front];
        front = (front + 1) % slots.length;
        size--;
        return value;
    }

    /** Throws when a condition does not hold. */
    static void check(boolean condition) {
        if (!condition) throw new AssertionError("check failed");
    }

    public static void main(String[] args) {
        Main waiting = new Main(4);
        for (char name : "ABC".toCharArray()) waiting.enqueue(name);
        check(waiting.dequeue() == 'A');
        waiting.enqueue('D');
        waiting.enqueue('E'); // wraps into slot 0
        for (char name : "BCDE".toCharArray()) check(waiting.dequeue() == name);
        check(waiting.size == 0);
        // In real code, use ArrayDeque.
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';

/** Fixed-capacity queue on a circular array. Array.shift() is O(n), so avoid it for long queues. */
class CircularQueue {
  #slots;
  #front = 0;
  #size = 0;

  constructor(capacity) {
    this.#slots = new Array(capacity);
  }

  /** Adds value at the rear; returns false when full. */
  enqueue(value) {
    if (this.#size === this.#slots.length) return false;
    this.#slots[(this.#front + this.#size) % this.#slots.length] = value;
    this.#size += 1;
    return true;
  }

  /** Removes and returns the front item, or undefined when empty. */
  dequeue() {
    if (this.#size === 0) return undefined;
    const value = this.#slots[this.#front];
    this.#slots[this.#front] = undefined; // let it be garbage collected
    this.#front = (this.#front + 1) % this.#slots.length;
    this.#size -= 1;
    return value;
  }
}

const waiting = new CircularQueue(4);
for (const name of 'ABC') assert.ok(waiting.enqueue(name));
assert.equal(waiting.dequeue(), 'A');
assert.ok(waiting.enqueue('D') && waiting.enqueue('E')); // E wraps into slot 0
assert.ok(!waiting.enqueue('F'));
for (const name of 'BCDE') assert.equal(waiting.dequeue(), name);
assert.equal(waiting.dequeue(), undefined);
```

### Rust

```rust
/// Fixed-capacity queue on a circular array. In real code, use `VecDeque`.
struct CircularQueue<T> {
    slots: Vec<Option<T>>,
    front: usize,
    size: usize,
}

impl<T> CircularQueue<T> {
    /// Creates a queue with room for capacity items.
    fn new(capacity: usize) -> Self {
        let slots = (0..capacity).map(|_| None).collect();
        CircularQueue { slots, front: 0, size: 0 }
    }

    /// Adds value at the rear, or gives it back as an error when full.
    fn enqueue(&mut self, value: T) -> Result<(), T> {
        if self.size == self.slots.len() {
            return Err(value);
        }
        let rear = (self.front + self.size) % self.slots.len();
        self.slots[rear] = Some(value);
        self.size += 1;
        Ok(())
    }

    /// Removes and returns the front item, or None when empty.
    fn dequeue(&mut self) -> Option<T> {
        if self.size == 0 {
            return None;
        }
        let value = self.slots[self.front].take();
        self.front = (self.front + 1) % self.slots.len();
        self.size -= 1;
        value
    }
}

fn main() {
    let mut waiting = CircularQueue::new(4);
    for name in "ABC".chars() {
        assert!(waiting.enqueue(name).is_ok());
    }
    assert_eq!(waiting.dequeue(), Some('A'));
    assert!(waiting.enqueue('D').is_ok() && waiting.enqueue('E').is_ok()); // E wraps into slot 0
    assert_eq!(waiting.enqueue('F'), Err('F'));
    for name in "BCDE".chars() {
        assert_eq!(waiting.dequeue(), Some(name));
    }
    assert_eq!(waiting.dequeue(), None);
}
```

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
