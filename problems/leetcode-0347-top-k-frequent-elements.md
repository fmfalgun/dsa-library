---
slug: leetcode-0347-top-k-frequent-elements
kind: problem
title: "Top K Frequent Elements"
summary: "Find the k values that occur most often in an array."
source: leetcode
source_id: "347"
url: https://leetcode.com/problems/top-k-frequent-elements/
difficulty: Medium
uses: [heap, hash-table, bucket-sort]
similar: [leetcode-0215-kth-largest-element-in-an-array]
languages: [python]
tags: [arrays, hashing, heaps]
status: unsolved
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Problem in my own words

Given integers and a number k, return the k values with the highest counts, in any order. The answer is unique.

## Constraints

Up to about 10^5 numbers; better than O(n log n) is asked for. Check the judge page for the exact limits.

## Key observation

No value can occur more often than n times. So the counts are small whole numbers and can be used directly as bucket positions, without comparing.

## Approaches

### Brute force

Count the values and sort them by count. O(n log n) time in the worst case.

### Optimal: buckets by count

Put each value into the bucket of its count and read the buckets from the highest count down. O(n) time and space. A heap of size k needs O(n log k).

## Solution

```python
from collections import Counter


def top_frequent(numbers: list[int], k: int) -> list[int]:
    """Return the k values that occur most often."""
    buckets: list[list[int]] = [[] for _ in range(len(numbers) + 1)]
    for value, count in Counter(numbers).items():
        buckets[count].append(value)
    by_count = [value for bucket in reversed(buckets) for value in bucket]
    return by_count[:k]


assert top_frequent([1, 1, 1, 2, 2, 3], 2) == [1, 2]
assert top_frequent([7], 1) == [7]
assert sorted(top_frequent([4, 4, 5, 5, 6], 2)) == [4, 5]
```

## Edge cases and pitfalls

- Buckets run from 0 to n, so n + 1 of them are needed.
- Stop after k values, also in the middle of a bucket.
- `Counter.most_common(k)` is the short version for real code.

## What this problem teaches

Counting with a `hash-table`, then avoiding a full sort: with `bucket-sort` when keys are small numbers, or with a `heap` when only k items matter.
