---
slug: radix-sort
kind: concept
title: Radix sort
summary: Sorts integers or fixed-length strings one digit at a time using a stable sort for each digit, in O(d(n + b)).
type: algorithm
aliases: [digital sort, lsd radix sort, msd radix sort]
complexity:
  best: {time: "O(d(n + b))", space: "O(n + b)"}
  average: {time: "O(d(n + b))", space: "O(n + b)"}
  worst: {time: "O(d(n + b))", space: "O(n + b)"}
prerequisites: [counting-sort]
tags: [sorting]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

To sort dates, sort by day, then by month, then by year. If each round keeps the order of ties, the last round leaves everything right. Radix sort does this with the digits of a number.

## How it works

Start with the least significant digit (LSD). Sort by that digit with a **stable** sort, then move to the next digit.

Sorting `[170, 45, 75, 90, 802, 24, 2, 66]`:

| After sorting by | Array |
| --- | --- |
| ones | 170 90 802 2 24 45 75 66 |
| tens | 802 2 24 45 66 170 75 90 |
| hundreds | 2 24 45 66 75 90 170 802 |

**Why it works.** After round i, the numbers are sorted by their last i digits. In round i + 1, numbers with different new digits are placed correctly by that digit. Numbers with the same new digit keep their earlier order, which was already right. This is why each round must be stable.

## Operations and complexity

Let d be the number of digits, b the base, and n the number of items. Each round is a counting sort in O(n + b), so the total is O(d(n + b)).

A larger base means fewer rounds but more counters. For 32-bit integers, base 256 needs only 4 rounds.

Stable: yes. In place: no.

**Compared with O(n log n).** For numbers up to n^c with base n, d is about c, so the time is O(c * n), which is linear for constant c. But for n distinct numbers, d must be at least log base b of n, so it is not linear in general.

## Implementation

```python
"""Radix sort for non-negative integers, least significant digit first."""


def sort_by_digit(values, place, base):
    """Return values stably sorted by the digit whose weight is place."""
    buckets = [[] for _ in range(base)]
    for value in values:
        buckets[value // place % base].append(value)
    return [value for bucket in buckets for value in bucket]


def radix_sort(values, base=10):
    """Return a sorted copy of values; raise ValueError for negative numbers."""
    if any(value < 0 for value in values):
        raise ValueError("radix_sort needs non-negative integers")
    result = list(values)
    largest = max(result, default=0)
    place = 1
    while place <= largest:
        result = sort_by_digit(result, place, base)
        place *= base
    return result


numbers = [170, 45, 75, 90, 802, 24, 2, 66]
assert sort_by_digit(numbers, 1, 10) == [170, 90, 802, 2, 24, 45, 75, 66]
assert radix_sort(numbers) == sorted(numbers)
assert radix_sort(numbers, base=256) == sorted(numbers)
assert radix_sort([]) == [] and radix_sort([0, 0]) == [0, 0]
```

## Variants

- **MSD radix sort**: starts from the most significant digit and recurses into each bucket. Good for strings of different lengths, and it can stop early.
- **American flag sort**: an in-place MSD version.
- **Negative numbers**: sort by absolute value in two groups, or add an offset to make everything non-negative.
- **Strings**: use character codes as digits.

## When to use / signals in a problem

- Many integers or fixed-length keys: phone numbers, IP addresses, dates, IDs.
- Building suffix arrays.
- Not worth it for small n or very long keys.

## Pitfalls

- Using an unstable sort for a round destroys the earlier rounds.
- Starting from the most significant digit without splitting into buckets gives a wrong order.
- Forgetting negative numbers.
- Calling it O(n) without stating the limits on d and b.

## Notes

A common exam question: sort n integers in the range 0 to n^2 - 1 in O(n). Write each number in base n. It has two digits, so two counting sort rounds of O(n + n) are enough.
