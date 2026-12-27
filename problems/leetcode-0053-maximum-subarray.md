---
slug: leetcode-0053-maximum-subarray
kind: problem
title: "Maximum Subarray"
summary: "Largest sum of a non-empty run of neighbouring items in an array."
source: leetcode
source_id: "53"
url: https://leetcode.com/problems/maximum-subarray/
difficulty: Medium
uses: [dynamic-programming, divide-and-conquer]
languages: [python]
tags: [arrays, dynamic-programming]
status: unsolved
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Problem in my own words

Given integers that may be negative, choose neighbouring items, at least one, so that their sum is as large as possible. Return the sum.

## Constraints

Up to about 10^5 numbers. Check the judge page for the exact limits.

## Key observation

The best run that ends at an item either extends the best run ending just before it, or starts fresh at this item. Extending helps only if the earlier sum is positive.

## Approaches

### Brute force

Add up every range with a running sum. O(n^2) time.

### Optimal: Kadane's algorithm

Keep the best sum that ends here and the best sum so far. O(n) time, O(1) space. The divide-and-conquer version needs O(n log n).

## Solution

```python
def max_subarray(numbers: list[int]) -> int:
    """Return the largest sum of a non-empty run of neighbours."""
    ending_here = best = numbers[0]
    for number in numbers[1:]:
        ending_here = max(number, ending_here + number)
        best = max(best, ending_here)
    return best


assert max_subarray([-2, 1, -3, 4, -1, 2, 1, -5, 4]) == 6
assert max_subarray([-3, -1, -2]) == -1
assert max_subarray([5]) == 5
```

## Edge cases and pitfalls

- If all numbers are negative, the answer is the largest one, not 0. Start with the first item, not with 0.
- An array with one item is its own answer.

## What this problem teaches

A small `dynamic-programming` state, "best result that ends exactly here", often gives a one-pass solution.
