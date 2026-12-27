---
slug: heap
kind: concept
title: Heap and priority queue
summary: A complete binary tree in an array where each parent is no larger than its children, giving O(1) minimum and O(log n) updates.
type: data-structure
aliases: [binary heap, priority queue, min-heap, max-heap]
complexity:
  peek: {time: "O(1)", space: "O(1)"}
  push: {time: "O(log n)", space: "O(1)"}
  pop: {time: "O(log n)", space: "O(1)"}
  build: {time: "O(n)", space: "O(1)"}
prerequisites: [binary-tree, dynamic-array]
related: [queue]
tags: [heaps, trees]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

A hospital emergency room does not treat patients in order of arrival. The most urgent goes first. You never need the full sorted list, only quick access to the next one. A heap does just enough ordering for that.

**Priority queue** is the behaviour (remove the most important item). **Heap** is the usual structure that provides it.

## How it works

A min-heap follows two rules:

1. **Shape**: it is a complete binary tree, so it fits in an array with no gaps.
2. **Order**: every parent is <= its children. So the minimum is at the root. Siblings are in no particular order.

With 0-based indexes, for the node at i:

| Relative | Index |
| --- | --- |
| parent | (i - 1) // 2 |
| left child | 2i + 1 |
| right child | 2i + 2 |

With 1-based indexes they are i // 2, 2i and 2i + 1. Exams often use this form.

**Push**: append at the end, then sift up, swapping with the parent while smaller. Pushing 1 onto `[2, 5, 4, 9]`:

```text
[2, 5, 4, 9, 1]   1 is at index 4, its parent is index 1 (5): swap
[2, 1, 4, 9, 5]   1 is at index 1, its parent is index 0 (2): swap
[1, 2, 4, 9, 5]   done
```

**Pop**: save the root, move the last item to the root, then sift down, swapping with the smaller child while larger. Popping from `[1, 2, 4, 9, 5]`:

```text
[5, 2, 4, 9]      the last item, 5, moved to the root; smaller child is 2: swap
[2, 5, 4, 9]      5 is at index 1, its only child is 9: done
```

**Build in O(n)**: sift down every non-leaf, from index n // 2 - 1 back to 0.

**Why the build is O(n).** Most nodes are near the bottom and can only move a little. At most n / 2^(h + 1), rounded up, nodes have height h, and each moves at most h levels. The sum of h / 2^h is 2, so the total is O(n). Pushing the items one by one is O(n log n) in the worst case, because most nodes sit near the bottom and may have to climb far.

## Operations and complexity

| Operation | Time |
| --- | --- |
| read the minimum | O(1) |
| push | O(log n) worst case, O(1) on average for random input |
| pop the minimum | O(log n) |
| build from n items | O(n) |
| change a key, position known | O(log n) |
| find an arbitrary item | O(n) |
| merge two binary heaps | O(n + m) |

## Implementation

```python
"""Binary min-heap in an array."""


class MinHeap:
    """Priority queue that always removes the smallest item."""

    def __init__(self, items=()):
        """Build a heap from items in O(n)."""
        self._items = list(items)
        for index in reversed(range(len(self._items) // 2)):
            self._sift_down(index)

    def __len__(self):
        """Return the number of items."""
        return len(self._items)

    def peek(self):
        """Return the smallest item; raise IndexError when empty."""
        return self._items[0]

    def push(self, value):
        """Add value in O(log n)."""
        self._items.append(value)
        self._sift_up(len(self._items) - 1)

    def pop(self):
        """Remove and return the smallest item; raise IndexError when empty."""
        if not self._items:
            raise IndexError("pop from an empty heap")
        smallest = self._items[0]
        last = self._items.pop()
        if self._items:
            self._items[0] = last
            self._sift_down(0)
        return smallest

    def _sift_up(self, index):
        """Move the item up until its parent is not larger."""
        items = self._items
        while index > 0 and items[index] < items[(index - 1) // 2]:
            parent = (index - 1) // 2
            items[index], items[parent] = items[parent], items[index]
            index = parent

    def _sift_down(self, index):
        """Move the item down until no child is smaller."""
        items = self._items
        while True:
            children = [child for child in (2 * index + 1, 2 * index + 2) if child < len(items)]
            smallest = min(children, key=items.__getitem__, default=index)
            if items[index] <= items[smallest]:
                return
            items[index], items[smallest] = items[smallest], items[index]
            index = smallest


heap = MinHeap([9, 5, 4, 2])
heap.push(1)
assert heap.peek() == 1
assert [heap.pop() for _ in range(5)] == [1, 2, 4, 5, 9]
assert len(heap) == 0
```

In real Python code, use `heapq`. It works on a plain list: `heappush`, `heappop`, `heapify`, `nsmallest`.

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>
#include <stdbool.h>
#include <stddef.h>

enum { CAPACITY = 64 };

typedef struct {
    int items[CAPACITY];
    size_t size;
} MinHeap;

/* Swaps two items. */
static void swap(int *first, int *second) {
    int saved = *first;
    *first = *second;
    *second = saved;
}

/* Adds value; returns false when the heap is full. */
bool push(MinHeap *heap, int value) {
    if (heap->size == CAPACITY) return false;
    size_t index = heap->size++;
    heap->items[index] = value;
    while (index > 0 && heap->items[index] < heap->items[(index - 1) / 2]) {
        swap(&heap->items[index], &heap->items[(index - 1) / 2]);
        index = (index - 1) / 2;
    }
    return true;
}

/* Moves the item at index down until no child is smaller. */
void sift_down(MinHeap *heap, size_t index) {
    for (;;) {
        size_t smallest = index;
        for (size_t child = 2 * index + 1; child <= 2 * index + 2 && child < heap->size; child++)
            if (heap->items[child] < heap->items[smallest]) smallest = child;
        if (smallest == index) return;
        swap(&heap->items[index], &heap->items[smallest]);
        index = smallest;
    }
}

/* Removes the smallest item into *value; returns false when the heap is empty. */
bool pop(MinHeap *heap, int *value) {
    if (heap->size == 0) return false;
    *value = heap->items[0];
    heap->items[0] = heap->items[--heap->size];
    sift_down(heap, 0);
    return true;
}

int main(void) {
    MinHeap heap = {0};
    int values[] = {9, 5, 4, 2, 1}, expected[] = {1, 2, 4, 5, 9}, smallest;
    for (int index = 0; index < 5; index++) assert(push(&heap, values[index]));
    for (int index = 0; index < 5; index++) assert(pop(&heap, &smallest) && smallest == expected[index]);
    assert(!pop(&heap, &smallest));
    return 0;
}
```

### C++

```cpp
#include <cassert>
#include <functional>
#include <queue>
#include <stdexcept>
#include <utility>
#include <vector>

class MinHeap {
public:
    /// Builds a heap from items in O(n).
    explicit MinHeap(std::vector<int> items = {}) : items_(std::move(items)) {
        for (std::size_t index = items_.size() / 2; index-- > 0;) sift_down(index);
    }

    bool empty() const { return items_.empty(); }

    /// Adds value in O(log n).
    void push(int value) {
        items_.push_back(value);
        for (std::size_t index = items_.size() - 1; index > 0 && items_[index] < items_[(index - 1) / 2];) {
            std::swap(items_[index], items_[(index - 1) / 2]);
            index = (index - 1) / 2;
        }
    }

    /// Removes and returns the smallest item; throws std::out_of_range when empty.
    int pop() {
        if (empty()) throw std::out_of_range("pop from an empty heap");
        int smallest = items_.front();
        items_.front() = items_.back();
        items_.pop_back();
        sift_down(0);
        return smallest;
    }

private:
    /// Moves the item at index down until no child is smaller.
    void sift_down(std::size_t index) {
        while (true) {
            std::size_t smallest = index;
            for (std::size_t child : {2 * index + 1, 2 * index + 2})
                if (child < items_.size() && items_[child] < items_[smallest]) smallest = child;
            if (smallest == index) return;
            std::swap(items_[index], items_[smallest]);
            index = smallest;
        }
    }

    std::vector<int> items_;
};

int main() {
    MinHeap heap({9, 5, 4, 2});
    heap.push(1);
    for (int expected : {1, 2, 4, 5, 9}) assert(heap.pop() == expected);
    assert(heap.empty());

    // In real code: std::priority_queue is a max-heap unless you pass std::greater.
    std::priority_queue<int, std::vector<int>, std::greater<>> standard;
    for (int value : {3, 1, 2}) standard.push(value);
    assert(standard.top() == 1);
}
```

### C# (.NET)

```csharp
var heap = new MinHeap([9, 5, 4, 2]);
heap.Push(1);
foreach (var expected in new[] { 1, 2, 4, 5, 9 }) Check(heap.Pop() == expected);
Check(heap.Count == 0);

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}

// Binary min-heap. In real code, use PriorityQueue<TElement, TPriority>.
class MinHeap
{
    private readonly List<int> items;

    // Builds a heap from the given values in O(n).
    public MinHeap(IEnumerable<int> values)
    {
        items = values.ToList();
        for (var index = items.Count / 2 - 1; index >= 0; index--) SiftDown(index);
    }

    public int Count => items.Count;

    // Adds value in O(log n).
    public void Push(int value)
    {
        items.Add(value);
        var index = items.Count - 1;
        while (index > 0 && items[index] < items[(index - 1) / 2])
        {
            Swap(index, (index - 1) / 2);
            index = (index - 1) / 2;
        }
    }

    // Removes and returns the smallest item; throws when empty.
    public int Pop()
    {
        if (Count == 0) throw new InvalidOperationException("pop from an empty heap");
        var smallest = items[0];
        items[0] = items[^1];
        items.RemoveAt(Count - 1);
        SiftDown(0);
        return smallest;
    }

    // Moves the item at index down until no child is smaller.
    private void SiftDown(int index)
    {
        while (true)
        {
            var smallest = index;
            for (var child = 2 * index + 1; child <= 2 * index + 2 && child < Count; child++)
                if (items[child] < items[smallest]) smallest = child;
            if (smallest == index) return;
            Swap(index, smallest);
            index = smallest;
        }
    }

    // Exchanges two items.
    private void Swap(int first, int second) => (items[first], items[second]) = (items[second], items[first]);
}
```

### Go

```go
package main

// minHeap is a binary heap. In real code, use container/heap.
type minHeap struct{ items []int }

// newMinHeap builds a heap from items in O(n) and takes over the slice.
func newMinHeap(items ...int) *minHeap {
	heap := &minHeap{items}
	for index := len(items)/2 - 1; index >= 0; index-- {
		heap.siftDown(index)
	}
	return heap
}

// push adds value in O(log n).
func (h *minHeap) push(value int) {
	h.items = append(h.items, value)
	for index := len(h.items) - 1; index > 0; {
		parent := (index - 1) / 2
		if h.items[parent] <= h.items[index] {
			return
		}
		h.items[parent], h.items[index] = h.items[index], h.items[parent]
		index = parent
	}
}

// pop removes and returns the smallest item; ok is false when the heap is empty.
func (h *minHeap) pop() (smallest int, ok bool) {
	if len(h.items) == 0 {
		return 0, false
	}
	smallest = h.items[0]
	last := len(h.items) - 1
	h.items[0] = h.items[last]
	h.items = h.items[:last]
	h.siftDown(0)
	return smallest, true
}

// siftDown moves the item at index down until no child is smaller.
func (h *minHeap) siftDown(index int) {
	for {
		smallest := index
		for child := 2*index + 1; child <= 2*index+2 && child < len(h.items); child++ {
			if h.items[child] < h.items[smallest] {
				smallest = child
			}
		}
		if smallest == index {
			return
		}
		h.items[index], h.items[smallest] = h.items[smallest], h.items[index]
		index = smallest
	}
}

func main() {
	heap := newMinHeap(9, 5, 4, 2)
	heap.push(1)
	for _, expected := range []int{1, 2, 4, 5, 9} {
		if smallest, ok := heap.pop(); !ok || smallest != expected {
			panic("check failed")
		}
	}
	if _, ok := heap.pop(); ok {
		panic("the heap should be empty")
	}
}
```

### Java

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;
import java.util.NoSuchElementException;

/** Binary min-heap. In real code, use PriorityQueue. */
public class Main {
    private final List<Integer> items;

    /** Builds a heap from the given values in O(n). */
    Main(List<Integer> values) {
        items = new ArrayList<>(values);
        for (int index = items.size() / 2 - 1; index >= 0; index--) siftDown(index);
    }

    /** Returns whether the item at first is smaller than the one at second. */
    private boolean isSmaller(int first, int second) {
        return items.get(first) < items.get(second);
    }

    /** Adds value in O(log n). */
    void push(int value) {
        items.add(value);
        int index = items.size() - 1;
        while (index > 0 && isSmaller(index, (index - 1) / 2)) {
            Collections.swap(items, index, (index - 1) / 2);
            index = (index - 1) / 2;
        }
    }

    /** Removes and returns the smallest item; throws when empty. */
    int pop() {
        if (items.isEmpty()) throw new NoSuchElementException("pop from an empty heap");
        int smallest = items.get(0);
        int last = items.remove(items.size() - 1);
        if (!items.isEmpty()) {
            items.set(0, last);
            siftDown(0);
        }
        return smallest;
    }

    /** Moves the item at index down until no child is smaller. */
    private void siftDown(int index) {
        while (true) {
            int smallest = index;
            for (int child = 2 * index + 1; child <= 2 * index + 2 && child < items.size(); child++) {
                if (isSmaller(child, smallest)) smallest = child;
            }
            if (smallest == index) return;
            Collections.swap(items, index, smallest);
            index = smallest;
        }
    }

    public static void main(String[] args) {
        Main heap = new Main(List.of(9, 5, 4, 2));
        heap.push(1);
        for (int expected : new int[] {1, 2, 4, 5, 9}) {
            if (heap.pop() != expected) throw new AssertionError("check failed");
        }
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';

/** Binary min-heap. JavaScript has no built-in one, so this is worth knowing by heart. */
class MinHeap {
  #items;

  /** Builds a heap from the given values in O(n). */
  constructor(values = []) {
    this.#items = [...values];
    for (let index = (this.#items.length >> 1) - 1; index >= 0; index -= 1) this.#siftDown(index);
  }

  get size() {
    return this.#items.length;
  }

  /** Adds value in O(log n). */
  push(value) {
    const items = this.#items;
    let index = items.push(value) - 1;
    while (index > 0) {
      const parent = (index - 1) >> 1;
      if (items[parent] <= items[index]) return;
      [items[parent], items[index]] = [items[index], items[parent]];
      index = parent;
    }
  }

  /** Removes and returns the smallest item, or undefined when empty. */
  pop() {
    const smallest = this.#items[0];
    const last = this.#items.pop();
    if (this.size > 0) {
      this.#items[0] = last;
      this.#siftDown(0);
    }
    return smallest;
  }

  /** Moves the item at index down until no child is smaller. */
  #siftDown(index) {
    const items = this.#items;
    while (true) {
      let smallest = index;
      for (const child of [2 * index + 1, 2 * index + 2]) {
        if (child < items.length && items[child] < items[smallest]) smallest = child;
      }
      if (smallest === index) return;
      [items[index], items[smallest]] = [items[smallest], items[index]];
      index = smallest;
    }
  }
}

const heap = new MinHeap([9, 5, 4, 2]);
heap.push(1);
for (const expected of [1, 2, 4, 5, 9]) assert.equal(heap.pop(), expected);
assert.equal(heap.pop(), undefined);
```

### Rust

```rust
use std::cmp::Reverse;
use std::collections::BinaryHeap;

/// Binary min-heap.
struct MinHeap<T> {
    items: Vec<T>,
}

impl<T: Ord> MinHeap<T> {
    /// Builds a heap from items in O(n).
    fn new(items: Vec<T>) -> Self {
        let mut heap = MinHeap { items };
        for index in (0..heap.items.len() / 2).rev() {
            heap.sift_down(index);
        }
        heap
    }

    /// Adds value in O(log n).
    fn push(&mut self, value: T) {
        self.items.push(value);
        let mut index = self.items.len() - 1;
        while index > 0 && self.items[index] < self.items[(index - 1) / 2] {
            self.items.swap(index, (index - 1) / 2);
            index = (index - 1) / 2;
        }
    }

    /// Removes and returns the smallest item, or None when empty.
    fn pop(&mut self) -> Option<T> {
        if self.items.is_empty() {
            return None;
        }
        let smallest = self.items.swap_remove(0); // the last item takes the root's place
        self.sift_down(0);
        Some(smallest)
    }

    /// Moves the item at index down until no child is smaller.
    fn sift_down(&mut self, mut index: usize) {
        loop {
            let mut smallest = index;
            for child in [2 * index + 1, 2 * index + 2] {
                if child < self.items.len() && self.items[child] < self.items[smallest] {
                    smallest = child;
                }
            }
            if smallest == index {
                return;
            }
            self.items.swap(index, smallest);
            index = smallest;
        }
    }
}

fn main() {
    let mut heap = MinHeap::new(vec![9, 5, 4, 2]);
    heap.push(1);
    for expected in [1, 2, 4, 5, 9] {
        assert_eq!(heap.pop(), Some(expected));
    }
    assert_eq!(heap.pop(), None);

    // In real code: BinaryHeap is a max-heap, and Reverse turns it round.
    let mut standard = BinaryHeap::from([Reverse(3), Reverse(1), Reverse(2)]);
    assert_eq!(standard.pop(), Some(Reverse(1)));
}
```

## Variants

- **Max-heap**: flip the comparison. With numbers in `heapq`, you can push negated values.
- **d-ary heap**: d children per node. Shallower, so pushes are cheaper and pops cost more.
- **Binomial heap**: merges in O(log n).
- **Fibonacci heap**: amortized O(1) decrease-key. Good in theory, rarely faster in practice.
- **Indexed heap**: remembers where each item is, so keys can be changed in O(log n).
- **Two heaps**: a max-heap for the lower half and a min-heap for the upper half give a running median.

## When to use / signals in a problem

- "Top k", "k-th largest", "k closest". Keep a heap of size k: O(n log k).
- Merging k sorted lists.
- Repeatedly taking the smallest or largest while new items arrive.
- Dijkstra, Prim, Huffman coding and event simulation.

## Pitfalls

- The array of a heap is not sorted. Only index 0 is guaranteed.
- For the k largest items, use a min-heap of size k, not a max-heap: its root is the one to throw out next.
- When sifting down, swap with the smaller child. Swapping with the other one breaks the order.
- In `heapq`, tuples with equal priority compare their next field, which fails if it cannot be compared. Add a counter: `(priority, counter, item)`.
- C++ `std::priority_queue` is a max-heap by default. Java's `PriorityQueue` is a min-heap.

## Notes

For exams, with distinct keys: the largest item of a min-heap is always in a leaf, so finding it needs about n/2 comparisons. The second smallest is a child of the root. Leaves occupy indexes n // 2 to n - 1 (0-based).
