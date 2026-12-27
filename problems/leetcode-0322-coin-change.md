---
slug: leetcode-0322-coin-change
kind: problem
title: "Coin Change"
summary: "Fewest coins that add up to an amount, with unlimited coins of each kind."
source: leetcode
source_id: "322"
url: https://leetcode.com/problems/coin-change/
difficulty: Medium
uses: [coin-change, dynamic-programming]
languages: [python]
tags: [dynamic-programming]
status: unsolved
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Problem in my own words

Given coin values and an amount, return the smallest number of coins with exactly this sum, or -1 if it is impossible. Every coin may be used any number of times.

## Constraints

Up to about 12 coin values and an amount of up to about 10^4. Check the judge page for the exact limits.

## Key observation

Some coin is the last one. Without it, the rest must be paid with the fewest coins too. So the best number for an amount is 1 plus the best number for the amount without that coin.

## Approaches

### Brute force

Recursion over all choices of the next coin. Exponential time, because the same amounts return again and again.

### Optimal: bottom-up table

Compute the fewest coins for every amount from 0 upwards. O(amount * coins) time, O(amount) space.

## Solution

```python
import math


def fewest_coins(coins: list[int], amount: int) -> int:
    """Return the fewest coins that add up to amount, or -1."""
    fewest: list[float] = [0]
    for target in range(1, amount + 1):
        options = (fewest[target - coin] + 1 for coin in coins if coin <= target)
        fewest.append(min(options, default=math.inf))
    return -1 if fewest[amount] == math.inf else int(fewest[amount])


assert fewest_coins([1, 2, 5], 11) == 3
assert fewest_coins([1, 3, 4], 6) == 2
assert fewest_coins([2], 3) == -1 and fewest_coins([2], 0) == 0
```

## Edge cases and pitfalls

- Always taking the largest coin fails: for 6 with coins 1, 3 and 4 it gives 4 + 1 + 1, but 3 + 3 is better.
- Amount 0 needs 0 coins.
- Use a value such as infinity for impossible amounts, not -1, or the minimum picks it.

## What this problem teaches

The classic case in which `greedy` fails and `dynamic-programming` works.
