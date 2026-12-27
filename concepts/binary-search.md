---
slug: binary-search
kind: concept
title: Binary search
summary: Halves a sorted range at every step to find a value or a boundary in O(log n).
type: algorithm
aliases: [lower bound, upper bound, binary search on the answer]
complexity:
  best: {time: "O(1)", space: "O(1)"}
  average: {time: "O(log n)", space: "O(1)"}
  worst: {time: "O(log n)", space: "O(1)"}
prerequisites: [arrays, divide-and-conquer]
related: [linear-search, two-pointers, binary-search-tree]
tags: [binary-search, searching, arrays]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

You open a dictionary in the middle. If your word comes earlier, you ignore the right half completely. Each look removes half of what is left, so a million entries need about 20 looks.

## How it works

Keep a range `low..high` that must contain the target if it exists. Compare the middle with the target:

- equal: found
- middle too small: `low = middle + 1`
- middle too large: `high = middle - 1`

Stop when `low > high`. Searching for 23 in `[2, 5, 8, 12, 16, 23, 38, 56, 72, 91]`:

| low | high | middle | value | Decision |
| --- | --- | --- | --- | --- |
| 0 | 9 | 4 | 16 | too small, go right |
| 5 | 9 | 7 | 56 | too large, go left |
| 5 | 6 | 5 | 23 | found at index 5 |

**The more useful form: find a boundary.** Suppose a condition is false for a while and then true for ever: `F F F T T T`. Binary search finds the first T. Lower bound (first value >= target) and upper bound (first value > target) are both this search, with different conditions.

Use a half-open range `[low, high)`:

- everything before `low` is known to be false
- everything from `high` on is known to be true
- when `low == high`, that is the first true position

**Binary search on the answer.** The array can be imaginary. If you can check whether a guess x works, and larger x keeps working once some x works, search over x itself. Example: the smallest ship capacity that delivers all packages in D days.

## Operations and complexity

| Operation | Time |
| --- | --- |
| search, lower bound, upper bound | O(log n) |
| count occurrences (upper minus lower bound) | O(log n) |
| search on the answer | O(cost of one check * log(range)) |

The worst case makes floor(log2 n) + 1 middle probes: 4 for n = 10. This is optimal for comparisons, because a decision tree with at least n possible outcomes has depth at least log2(n). Recursion would add O(log n) stack space.

## Implementation

```python
"""Binary search for a value, for a boundary, and on the answer."""


def binary_search(values, target):
    """Return an index of target in sorted values, or -1 if absent."""
    low, high = 0, len(values) - 1
    while low <= high:
        middle = low + (high - low) // 2
        if values[middle] == target:
            return middle
        if values[middle] < target:
            low = middle + 1
        else:
            high = middle - 1
    return -1


def first_true(low, high, condition):
    """Return the first position in [low, high) where condition holds, else high.

    The condition must be false up to some point and true from there on.
    """
    while low < high:
        middle = low + (high - low) // 2
        if condition(middle):
            high = middle
        else:
            low = middle + 1
    return low


def lower_bound(values, target):
    """Return the index of the first value >= target."""
    return first_true(0, len(values), lambda index: values[index] >= target)


def upper_bound(values, target):
    """Return the index of the first value > target."""
    return first_true(0, len(values), lambda index: values[index] > target)


def days_needed(weights, capacity):
    """Return the days to ship weights in order with this daily capacity."""
    days, load = 1, 0
    for weight in weights:
        if load + weight > capacity:
            days, load = days + 1, 0
        load += weight
    return days


def smallest_capacity(weights, day_limit):
    """Return the smallest daily capacity that ships everything within day_limit."""
    return first_true(max(weights), sum(weights), lambda capacity: days_needed(weights, capacity) <= day_limit)


numbers = [2, 5, 8, 12, 16, 23, 38, 56, 72, 91]
assert binary_search(numbers, 23) == 5 and binary_search(numbers, 24) == -1
repeated = [1, 2, 2, 2, 3]
assert lower_bound(repeated, 2) == 1 and upper_bound(repeated, 2) == 4
assert upper_bound(repeated, 2) - lower_bound(repeated, 2) == 3  # occurrences
assert lower_bound(repeated, 9) == 5
assert smallest_capacity([1, 2, 3, 4, 5, 6, 7, 8, 9, 10], 5) == 15
```

In real Python code, use `bisect.bisect_left` and `bisect.bisect_right`.

## Variants

- **Rotated sorted array**: at least one half is always sorted. Check whether the target lies in that half.
- **Exponential search**: double the bound until it passes the target, then binary search. Good for unknown or infinite length.
- **Interpolation search**: guesses the position from the value. O(log log n) on evenly spread data, O(n) at worst.
- **Real numbers**: repeat a fixed number of times, such as 100, instead of comparing for equality.
- **Ternary search**: finds the peak of a function that rises and then falls.

## When to use / signals in a problem

- Sorted input, or a required time of O(log n).
- "Minimise the maximum", "maximise the minimum", or "smallest x such that".
- A yes/no check that changes from no to yes only once.

## Pitfalls

- Infinite loops: with `low < high` and `low = middle`, the middle must round up.
- Mixing styles. A closed range uses `low <= high` and `middle - 1`; a half-open range uses `low < high` and `high = middle`.
- `(low + high) / 2` can overflow fixed-size integers in C, C++ and Java. `low + (high - low) / 2` does not.
- With duplicates, the plain version returns any match, not the first.
- Unsorted input gives wrong answers without any error.
- On a linked list, reaching the middle is O(n), so the advantage is lost.

## Notes

To prove a version correct, state what is known about everything outside the range, check that each branch keeps it true, and check that the range always gets smaller.
