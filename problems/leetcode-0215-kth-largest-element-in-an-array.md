---
slug: leetcode-0215-kth-largest-element-in-an-array
kind: problem
title: "Kth Largest Element in an Array"
summary: "Find the k-th largest item of an unsorted array."
source: leetcode
source_id: "215"
url: https://leetcode.com/problems/kth-largest-element-in-an-array/
difficulty: Medium
uses: [heap, quickselect]
languages: [python]
tags: [arrays, heaps, sorting]
status: unsolved
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Problem in my own words

Return the item that would stand at position k if the array were sorted from largest to smallest. Repeated values count separately.

## Constraints

Up to about 10^5 numbers, with k between 1 and their count. Check the judge page for the exact limits.

## Key observation

Only the k largest items matter. In a min-heap with exactly these k items, the root is the smallest of them, which is the answer.

## Approaches

### Brute force

Sort everything. O(n log n) time.

### Optimal: min-heap of size k

Keep the k largest items seen so far and replace the root when a larger one arrives. O(n log k) time, O(k) space. `quickselect` needs O(n) on average but O(n^2) in the worst case.

## Solution

```python
import heapq


def kth_largest(numbers: list[int], k: int) -> int:
    """Return the k-th largest number, counting repeats."""
    largest = numbers[:k]
    heapq.heapify(largest)
    for number in numbers[k:]:
        if number > largest[0]:
            heapq.heapreplace(largest, number)
    return largest[0]


assert kth_largest([3, 2, 1, 5, 6, 4], 2) == 5
assert kth_largest([3, 2, 3, 1, 2, 4, 5, 5, 6], 4) == 4
assert kth_largest([5, 5, 1], 2) == 5
```

## Edge cases and pitfalls

- Repeated values count: the second largest of `[5, 5, 1]` is 5.
- The k largest items need a min-heap, not a max-heap.
- For `quickselect`, use a random pivot and three-way partitioning, or sorted and repeated inputs are slow.

## What this problem teaches

A `heap` of fixed size is the standard answer for "top k", also when the data arrives as a stream.
