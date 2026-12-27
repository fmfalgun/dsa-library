---
slug: monotonic-deque
kind: concept
title: Monotonic deque
summary: A double-ended queue kept sorted so the front always holds the window's maximum or minimum.
type: data-structure
aliases: [monotone queue]
prerequisites: [arrays]
complexity:
  push: {time: "O(1) amortized", space: "O(k)"}
  query-front: {time: "O(1)", space: "O(1)"}
tags: [arrays, stacks-queues, sliding-window]
status: draft
show_on: [portfolio]
created: 2026-11-18
updated: 2026-12-27
---

## Intuition

If a newer element is at least as large as an older one, the older one can never be the maximum of any window that still contains the newer one, because the newer one leaves later. So drop the older element for good.

## How it works

Store indices, not values. For a maximum deque: before pushing index `i`, pop from the back while `a[back] <= a[i]`; push `i`; pop from the front while the front index has left the window. The front is the maximum.

## Operations and complexity

Each index is pushed once and popped once, so n operations cost O(n) in total: amortized O(1) each. Space is at most the window size k.

## Implementation

```python
"""Window maximums with a monotonic deque."""

from collections import deque


def window_maximums(values, size):
    """Return the maximum of every window of size neighbouring values."""
    candidates = deque()  # indices; their values decrease from front to back
    maximums = []
    for index, value in enumerate(values):
        while candidates and values[candidates[-1]] <= value:
            candidates.pop()
        candidates.append(index)
        if candidates[0] <= index - size:
            candidates.popleft()
        if index >= size - 1:
            maximums.append(values[candidates[0]])
    return maximums


assert window_maximums([1, 3, -1, -3, 5, 3, 6, 7], 3) == [3, 3, 5, 5, 6, 7]
assert window_maximums([4, 2], 1) == [4, 2]
```

At most one index expires per step, because the window moves by one, so an `if` is enough for the front.

## Variants

Use `>=` and the opposite comparison for a minimum deque; the same shape with a stack (no front removal) is the monotonic stack.

## When to use / signals in a problem

A moving window and a query for its maximum or minimum, or any DP transition of the form `max over the last k states`.

## Pitfalls

- Storing values loses the index you need for expiry.
- Mixing `<` and `<=` changes how ties are handled; both work for the maximum but pick one and be consistent.

## Notes

Used by `sliding-window` when the summary is not invertible.
