---
slug: coin-change
kind: concept
title: Coin change
summary: Find the fewest coins (or the number of ways) that make a target amount from given denominations.
type: algorithm
aliases: [minimum coins]
prerequisites: [dynamic-programming]
related: [greedy]
complexity:
  min-coins-dp: {time: "O(amount * coins)", space: "O(amount)"}
tags: [dynamic-programming, greedy]
status: draft
show_on: [portfolio]
created: 2026-11-18
updated: 2026-12-27
---

## Intuition

The best way to make `x` ends with some coin `c`, and before that coin you were making `x - c` in the best possible way.

## How it works

**Fewest coins.** `best[0] = 0`. For each amount x from 1 to the target, `best[x] = 1 + min(best[x - c])` over all coins c <= x for which x - c can be made.

With coins 1, 3, 4:

| Amount | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| fewest coins | 0 | 1 | 2 | 1 | 1 | 2 | 2 |

For 6 the choices are 1 + best[5] = 3, 1 + best[3] = 2 and 1 + best[2] = 3. The best is 3 + 3. Greedy would take 4 + 1 + 1, which is three coins.

**Number of ways.** `ways[0] = 1`, and `ways[x] += ways[x - c]`. The order of the loops decides what is counted:

| Outer loop | Counts | Ways to make 3 with coins 1 and 2 |
| --- | --- | --- |
| coins | combinations | 1+1+1, 1+2: 2 ways |
| amounts | ordered sequences | 1+1+1, 1+2, 2+1: 3 ways |

With the coins outside, all uses of one coin are decided before the next coin, so each combination has only one order.

## Operations and complexity

| Task | Time | Space |
| --- | --- | --- |
| fewest coins | O(amount * coins) | O(amount) |
| number of ways | O(amount * coins) | O(amount) |
| greedy, only for suitable coin systems | O(coins) after sorting | O(1) |

This is pseudo-polynomial: it depends on the value of the amount, not on its number of digits.

## Implementation

```python
"""Coin change: fewest coins, the coins themselves, and the number of ways."""

import math


def fewest_coins(coins, amount):
    """Return a shortest list of coins that adds up to amount, or None if impossible."""
    best = [0] + [math.inf] * amount
    last_coin = [None] * (amount + 1)
    for total in range(1, amount + 1):
        for coin in coins:
            if coin <= total and best[total - coin] + 1 < best[total]:
                best[total] = best[total - coin] + 1
                last_coin[total] = coin
    if best[amount] == math.inf:
        return None
    chosen = []
    while amount > 0:
        chosen.append(last_coin[amount])
        amount -= last_coin[amount]
    return chosen


def count_combinations(coins, amount):
    """Return the number of ways to make amount when the order does not matter."""
    ways = [1] + [0] * amount
    for coin in coins:
        for total in range(coin, amount + 1):
            ways[total] += ways[total - coin]
    return ways[amount]


def count_sequences(coins, amount):
    """Return the number of ways to make amount when the order matters."""
    ways = [1] + [0] * amount
    for total in range(1, amount + 1):
        ways[total] = sum(ways[total - coin] for coin in coins if coin <= total)
    return ways[amount]


assert fewest_coins([1, 3, 4], 6) == [3, 3]
assert fewest_coins([2], 3) is None and fewest_coins([2], 0) == []
assert count_combinations([1, 2], 3) == 2 and count_sequences([1, 2], 3) == 3
assert count_combinations([1, 2, 5], 5) == 4
```

## Variants

- **Each coin once**: this is 0/1 knapsack. Go through the amounts from high to low.
- **Limited number of each coin**: bounded knapsack.
- **Climbing stairs**: ordered sequences with the step sizes as coins.
- **Perfect squares**: the coins are 1, 4, 9, 16 and so on.
- **As a graph**: amounts are vertices and coins are edges of cost 1, so BFS also finds the fewest coins.

## When to use / signals in a problem

A target built from unlimited items of fixed sizes.

## Pitfalls

- Using greedy for any coin system. It works for systems such as 1, 5, 10, 25, but not for 1, 3, 4.
- The wrong loop order when counting.
- Returning infinity instead of reporting that the amount cannot be made.
- Forgetting `ways[0] = 1`: there is exactly one way to make nothing.
- Adding 1 to a "largest integer" marker, which overflows in C++ and Java.

## Notes

The fewest coins version is the unbounded knapsack with a minimum instead of a maximum. The discussion on why greedy fails for coin change covers the greedy question in detail.
