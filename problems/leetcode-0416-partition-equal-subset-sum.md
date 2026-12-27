---
slug: leetcode-0416-partition-equal-subset-sum
kind: problem
title: "Partition Equal Subset Sum"
summary: "Decide whether an array can be split into two parts with equal sums."
source: leetcode
source_id: "416"
url: https://leetcode.com/problems/partition-equal-subset-sum/
difficulty: Medium
uses: [knapsack, dynamic-programming, bit-manipulation]
languages: [python]
tags: [dynamic-programming, arrays]
status: unsolved
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Problem in my own words

Given positive integers, decide whether they can be divided into two groups that have the same sum. Every number must be in exactly one group.

## Constraints

Up to about 200 numbers with values of up to about 100. Check the judge page for the exact limits.

## Key observation

Both groups have the same sum exactly when one group has half of the total. So the question becomes: can some of the numbers add up to half? That is a knapsack without values.

## Approaches

### Brute force

Try all subsets. O(2^n) time.

### Optimal: reachable sums

Keep the set of sums that can be reached and add each number to all of them. O(n * total) time, O(total) space.

## Solution

```python
def can_partition(numbers: list[int]) -> bool:
    """Return whether the numbers can be split into two groups of equal sum."""
    half, odd = divmod(sum(numbers), 2)
    if odd:
        return False
    reachable = {0}
    for number in numbers:
        reachable |= {total + number for total in reachable if total + number <= half}
    return half in reachable


assert can_partition([1, 5, 11, 5])
assert not can_partition([1, 2, 3, 5])
assert not can_partition([1, 1, 4])
```

## Edge cases and pitfalls

- An odd total makes it impossible at once.
- With a table instead of a set, go through the sums from high to low, or a number is used twice.
- A number larger than half of the total makes it impossible.

## What this problem teaches

Recognising a `knapsack` problem behind other words: choose items, each at most once, to hit a target.
