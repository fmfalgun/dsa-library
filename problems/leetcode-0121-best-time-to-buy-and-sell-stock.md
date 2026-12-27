---
slug: leetcode-0121-best-time-to-buy-and-sell-stock
kind: problem
title: "Best Time to Buy and Sell Stock"
summary: "Largest profit from buying once and selling once on a later day."
source: leetcode
source_id: "121"
url: https://leetcode.com/problems/best-time-to-buy-and-sell-stock/
difficulty: Easy
uses: [greedy, dynamic-programming]
similar: [leetcode-0053-maximum-subarray]
languages: [python]
tags: [arrays, greedy]
status: unsolved
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Problem in my own words

Given the price of a share on each day, choose one day to buy and a later day to sell. Return the largest profit, or 0 if no trade earns money.

## Constraints

Up to about 10^5 days. Check the judge page for the exact limits.

## Key observation

For a fixed selling day, the best buying day is the cheapest day before it. That minimum can be kept while reading the prices.

## Approaches

### Brute force

Try every pair of days. O(n^2) time.

### Optimal: one pass with the lowest price so far

For each day, compare the profit of selling today with the best one, then update the lowest price. O(n) time, O(1) space.

## Solution

```python
import math


def max_profit(prices: list[int]) -> int:
    """Return the best profit of one purchase and one later sale."""
    lowest = math.inf
    best = 0
    for price in prices:
        best = max(best, price - lowest)
        lowest = min(lowest, price)
    return best


assert max_profit([7, 1, 5, 3, 6, 4]) == 5
assert max_profit([7, 6, 4, 3, 1]) == 0
assert max_profit([3]) == 0
```

## Edge cases and pitfalls

- Falling prices give 0, not a negative profit.
- The overall minimum and maximum are not the answer if the maximum comes first.
- One day allows no trade.

## What this problem teaches

Fix one end and keep the best choice for the other end. Seen as daily price changes, this is the `leetcode-0053-maximum-subarray` problem.
