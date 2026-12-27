---
slug: leetcode-0155-min-stack
kind: problem
title: "Min Stack"
summary: "A stack that also returns its smallest item in O(1)."
source: leetcode
source_id: "155"
url: https://leetcode.com/problems/min-stack/
difficulty: Medium
uses: [stack]
languages: [python]
tags: [stacks-queues]
status: unsolved
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Problem in my own words

Build a stack with push, pop and top, plus an operation that returns the smallest stored item. Every operation must take O(1).

## Constraints

Up to about 3 * 10^4 calls; pop, top and minimum are only called when the stack is not empty. Check the judge page for the exact limits.

## Key observation

Everything below an item stays unchanged while the item is on the stack. So the minimum at the time of its push stays correct until it is popped, and it can be stored with the item.

## Approaches

### Brute force

Search the whole stack for each request. O(n) time per request.

### Optimal: store the minimum with each item

Push pairs of value and minimum so far. All operations are O(1), with O(n) extra space.

## Solution

```python
class MinStack:
    """A stack that knows its smallest item."""

    def __init__(self) -> None:
        self.pairs: list[tuple[int, int]] = []  # value and smallest value up to here

    def push(self, value: int) -> None:
        """Add value on top."""
        smallest = min(value, self.pairs[-1][1]) if self.pairs else value
        self.pairs.append((value, smallest))

    def pop(self) -> None:
        """Remove the top item."""
        self.pairs.pop()

    def top(self) -> int:
        """Return the top item."""
        return self.pairs[-1][0]

    def get_min(self) -> int:
        """Return the smallest item."""
        return self.pairs[-1][1]


stack = MinStack()
for value in (-2, 0, -3, -3):
    stack.push(value)
assert stack.get_min() == -3
stack.pop()
assert stack.get_min() == -3
stack.pop()
assert (stack.top(), stack.get_min()) == (0, -2)
```

## Edge cases and pitfalls

- One variable for the minimum is not enough: after popping the minimum, the previous one is needed.
- Repeated minimums must survive one pop.
- With a second stack of minimums, push on `<=` and not only on `<`.

## What this problem teaches

A `stack` can carry a summary of everything below each item. Any running result works, such as a maximum or a sum.
