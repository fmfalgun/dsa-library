---
slug: leetcode-0739-daily-temperatures
kind: problem
title: "Daily Temperatures"
summary: "For each day, the number of days until a warmer one."
source: leetcode
source_id: "739"
url: https://leetcode.com/problems/daily-temperatures/
difficulty: Medium
uses: [monotonic-stack]
languages: [python]
tags: [arrays, stacks-queues]
status: unsolved
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Problem in my own words

Given one temperature per day, return for each day how many days later the first warmer day comes, or 0 if none follows.

## Constraints

Up to about 10^5 days. Check the judge page for the exact limits.

## Key observation

A warm day answers all earlier colder days that are still waiting. The waiting days always have temperatures that do not rise, so the coldest one is on top of a stack and is answered first.

## Approaches

### Brute force

Scan forward from each day. O(n^2) time.

### Optimal: monotonic stack

Keep the days that still wait. Each new day removes and answers all colder ones. Each day is pushed and popped at most once, so O(n) time and O(n) space.

## Solution

```python
def days_until_warmer(temperatures: list[int]) -> list[int]:
    """Return, for each day, the wait for a warmer day, or 0."""
    wait = [0] * len(temperatures)
    waiting: list[int] = []  # days whose temperatures never rise
    for day, temperature in enumerate(temperatures):
        while waiting and temperatures[waiting[-1]] < temperature:
            colder_day = waiting.pop()
            wait[colder_day] = day - colder_day
        waiting.append(day)
    return wait


assert days_until_warmer([73, 74, 75, 71, 69, 72, 76, 73]) == [1, 1, 4, 2, 1, 1, 0, 0]
assert days_until_warmer([30, 30]) == [0, 0]
```

## Edge cases and pitfalls

- Store positions, not temperatures, because the answer is a distance.
- Equal temperatures are not warmer, so compare with `<`.
- Days left on the stack keep the answer 0.

## What this problem teaches

"Next greater item" problems call for a `monotonic-stack`.
