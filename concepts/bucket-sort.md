---
slug: bucket-sort
kind: concept
title: Bucket sort
summary: Spreads items into ranges, sorts each range and joins them; O(n) on average when values are evenly spread.
type: algorithm
aliases: [bin sort]
complexity:
  best: {time: "O(n + b)", space: "O(n + b)"}
  average: {time: "O(n + n^2/b + b)", space: "O(n + b)"}
  worst: {time: "O(n^2)", space: "O(n + b)"}
prerequisites: [insertion-sort]
related: [counting-sort, radix-sort, hash-table]
tags: [sorting]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

A post office first sorts letters into boxes by area. Each box is small, so sorting inside it is quick. If the letters are spread evenly, no box gets too full.

## How it works

1. Make b empty buckets, each covering an equal part of the value range.
2. Put each item in the bucket for its value.
3. Sort each bucket, usually with insertion sort.
4. Join the buckets in order.

With 5 buckets for values in [0, 1), the bucket is `int(value * 5)`. For `[0.78, 0.17, 0.39, 0.26, 0.72]`:

| Bucket | Range | Items | Sorted |
| --- | --- | --- | --- |
| 0 | 0.0 to 0.2 | 0.17 | 0.17 |
| 1 | 0.2 to 0.4 | 0.39, 0.26 | 0.26, 0.39 |
| 2 | 0.4 to 0.6 | none | none |
| 3 | 0.6 to 0.8 | 0.78, 0.72 | 0.72, 0.78 |
| 4 | 0.8 to 1.0 | none | none |

Joined: `[0.17, 0.26, 0.39, 0.72, 0.78]`.

It is correct because every item in an earlier bucket is smaller than every item in a later one.

## Operations and complexity

| Case | Time |
| --- | --- |
| evenly spread, b about n | O(n) expected |
| everything in one bucket | O(n^2) with insertion sort, O(n log n) with merge sort |

**Why O(n) on average.** With n items spread uniformly over n buckets, the expected square of a bucket's size is 2 - 1/n. Sorting costs at most a constant times that per bucket, so the total over n buckets is O(n).

Space is O(n + b). It is stable if items are added in order and the inner sort is stable.

## Implementation

```python
"""Bucket sort for numbers in any range."""


def insertion_sort(values):
    """Sort a short list in place."""
    for index in range(1, len(values)):
        current, gap = values[index], index
        while gap > 0 and values[gap - 1] > current:
            values[gap] = values[gap - 1]
            gap -= 1
        values[gap] = current


def bucket_sort(values):
    """Return a sorted copy of values, using one bucket per item."""
    if not values:
        return []
    lowest, highest = min(values), max(values)
    if lowest == highest:
        return list(values)
    bucket_count = len(values)
    buckets = [[] for _ in range(bucket_count)]
    for value in values:
        share = (value - lowest) / (highest - lowest)  # 0.0 to 1.0
        buckets[min(int(share * bucket_count), bucket_count - 1)].append(value)
    for bucket in buckets:
        insertion_sort(bucket)
    return [value for bucket in buckets for value in bucket]


assert bucket_sort([0.78, 0.17, 0.39, 0.26, 0.72]) == [0.17, 0.26, 0.39, 0.72, 0.78]
assert bucket_sort([5, -2, 9, 0, 5]) == [-2, 0, 5, 5, 9]
assert bucket_sort([]) == [] and bucket_sort([3, 3]) == [3, 3]
```

## Variants

- **Counting sort**: the extreme case of one bucket per possible value.
- **Radix sort**: repeats bucketing for each digit.
- **Sample sort**: picks the ranges from a sample of the data, so uneven data still spreads well. Used on parallel systems.
- **Buckets without sorting**: the maximum gap problem needs only the minimum and maximum of each bucket.

## When to use / signals in a problem

- Floating-point values spread evenly over a known range.
- Top k frequent items: use the frequency as the bucket index, for O(n).
- Data too big for memory: write buckets to files and sort each file.

## Pitfalls

- Uneven data puts most items in a few buckets.
- The largest value gives a share of exactly 1.0, which is one bucket too far. Clamp it, as above.
- Dividing by zero when all values are equal.
- Creating the buckets with `[[]] * b` in Python, which makes b references to one list.

## Notes

**Comparison of the sorts in this library**

| Sort | Average | Worst | Extra space | Stable |
| --- | --- | --- | --- | --- |
| bubble | O(n^2) | O(n^2) | O(1) | yes |
| selection | O(n^2) | O(n^2) | O(1) | no |
| insertion | O(n^2) | O(n^2) | O(1) | yes |
| merge | O(n log n) | O(n log n) | O(n) | yes |
| quick | O(n log n) | O(n^2) | O(log n) | no |
| heap | O(n log n) | O(n log n) | O(1) | no |
| counting | O(n + k) | O(n + k) | O(n + k) | yes |
| radix | O(d(n + b)) | O(d(n + b)) | O(n + b) | yes |
| bucket | O(n) if evenly spread | O(n^2) | O(n + b) | yes, with a stable inner sort |
