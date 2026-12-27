---
slug: leetcode-0295-find-median-from-data-stream
kind: problem
title: "Find Median from Data Stream"
summary: "Keep a growing collection of numbers and return its median at any time."
source: leetcode
source_id: "295"
url: https://leetcode.com/problems/find-median-from-data-stream/
difficulty: Hard
uses: [heap]
similar: [leetcode-0215-kth-largest-element-in-an-array]
languages: [python]
tags: [heaps, sorting]
status: unsolved
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Problem in my own words

Build a class to which numbers are added one by one. At any time it must return the median: the middle number, or the average of the two middle ones.

## Constraints

Up to about 5 * 10^4 calls. Check the judge page for the exact limits.

## Key observation

The median only needs the border between the smaller half and the larger half. A max-heap of the smaller half and a min-heap of the larger half keep both border items at their roots.

## Approaches

### Brute force

Keep a sorted list. Finding the place takes O(log n), but inserting takes O(n).

### Optimal: two heaps

Push each number through one heap into the other, so that the halves stay ordered, and keep their sizes within one. O(log n) per insertion, O(1) per median, O(n) space.

## Solution

```python
import heapq


class MedianFinder:
    """Returns the median of all numbers added so far."""

    def __init__(self) -> None:
        self.smaller: list[int] = []  # max-heap: negated numbers
        self.larger: list[int] = []  # min-heap; smaller has the same size or one more

    def add(self, number: int) -> None:
        """Add a number and keep both halves ordered and balanced."""
        moved = -heapq.heappushpop(self.smaller, -number)
        heapq.heappush(self.larger, moved)
        if len(self.larger) > len(self.smaller):
            heapq.heappush(self.smaller, -heapq.heappop(self.larger))

    def median(self) -> float:
        """Return the median; at least one number must have been added."""
        if len(self.smaller) > len(self.larger):
            return -self.smaller[0]
        return (self.larger[0] - self.smaller[0]) / 2


finder = MedianFinder()
medians = []
for number in (5, 2, 8, 1):
    finder.add(number)
    medians.append(finder.median())
assert medians == [5, 3.5, 5, 3.5]
```

## Edge cases and pitfalls

- The new number must pass through the other heap, or it can land in the wrong half.
- `heapq` offers min-heaps in every Python version, so store negative numbers for the max-heap.
- For an even count, return the average as a fraction and do not round.

## What this problem teaches

Two `heap` structures facing each other keep the middle of a changing collection without sorting it.
