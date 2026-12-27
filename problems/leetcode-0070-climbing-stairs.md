---
slug: leetcode-0070-climbing-stairs
kind: problem
title: "Climbing Stairs"
summary: "Number of ways to climb n steps when taking one or two steps at a time."
source: leetcode
source_id: "70"
url: https://leetcode.com/problems/climbing-stairs/
difficulty: Easy
uses: [dynamic-programming, recursion]
languages: [python]
tags: [dynamic-programming]
status: unsolved
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Problem in my own words

A staircase has n steps. With every move you climb one or two of them. Count the different sequences of moves that end exactly at the top.

## Constraints

n is at most about 45. Check the judge page for the exact limits.

## Key observation

The last move was either one step or two. So the number of ways to reach step n is the number for n - 1 plus the number for n - 2.

## Approaches

### Brute force

Plain recursion on that rule. It solves the same small cases again and again: O(2^n) time.

### Optimal: bottom-up with two variables

Compute the counts from the bottom and keep only the last two. O(n) time, O(1) space.

## Solution

```python
def count_ways(steps: int) -> int:
    """Return the number of ways to climb steps with moves of 1 or 2."""
    before, current = 0, 1
    for _ in range(steps):
        before, current = current, before + current
    return current


assert [count_ways(steps) for steps in range(1, 6)] == [1, 2, 3, 5, 8]
assert count_ways(45) == 1836311903
```

## Edge cases and pitfalls

- Order matters: 1 + 2 and 2 + 1 are different ways.
- One step has 1 way and two steps have 2 ways.
- The numbers are Fibonacci numbers, shifted by one position.

## What this problem teaches

The first example of `dynamic-programming`: write the recursion, see the repeated cases, then store or roll the results.
