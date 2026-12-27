---
slug: leetcode-0560-subarray-sum-equals-k
kind: problem
title: "Subarray Sum Equals K"
summary: "Count the runs of neighbouring items with a given sum."
source: leetcode
source_id: "560"
url: https://leetcode.com/problems/subarray-sum-equals-k/
difficulty: Medium
uses: [prefix-sums, hash-table]
similar: [leetcode-0001-two-sum]
languages: [python]
tags: [arrays, prefix-sums, hashing]
status: unsolved
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Problem in my own words

Given integers, which may be negative, and a number k, return how many runs of neighbouring items add up to exactly k.

## Constraints

Up to about 2 * 10^4 numbers. Check the judge page for the exact limits.

## Key observation

The sum of a run is the difference of two prefix sums. So at each end, count the earlier prefix sums that equal the current one minus k.

## Approaches

### Brute force

Add up every run with a running sum. O(n^2) time.

### Optimal: prefix sums and a hash table

Keep how often each prefix sum occurred. O(n) time on average, O(n) space.

## Solution

```python
from collections import Counter


def count_runs_with_sum(numbers: list[int], wanted: int) -> int:
    """Return how many runs of neighbours add up to wanted."""
    seen = Counter({0: 1})  # the empty prefix
    prefix = runs = 0
    for number in numbers:
        prefix += number
        runs += seen[prefix - wanted]
        seen[prefix] += 1
    return runs


assert count_runs_with_sum([1, 1, 1], 2) == 2
assert count_runs_with_sum([1, -1, 0], 0) == 3
assert count_runs_with_sum([1, 2], 0) == 0
```

## Edge cases and pitfalls

- A sliding window fails here, because negative numbers can lower the sum again.
- The empty prefix with sum 0 must be counted once at the start.
- Look up before storing the current sum, or k = 0 counts empty runs.

## What this problem teaches

`prefix-sums` turn questions about runs into questions about pairs, and pairs are found with a `hash-table` as in two-sum.
