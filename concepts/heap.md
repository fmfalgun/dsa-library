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
