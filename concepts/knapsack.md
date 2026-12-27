---
slug: knapsack
kind: concept
title: Knapsack problem
summary: Chooses items with weights and values to get the most value within a weight limit, by dynamic programming in O(nW).
type: algorithm
aliases: [0/1 knapsack, unbounded knapsack, fractional knapsack]
complexity:
  zero-one: {time: "O(n * W)", space: "O(W)"}
  unbounded: {time: "O(n * W)", space: "O(W)"}
  fractional: {time: "O(n log n)", space: "O(n)"}
prerequisites: [dynamic-programming]
related: [coin-change, greedy]
tags: [dynamic-programming, greedy]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

You pack a bag that can carry 7 kg. Each item has a weight and a value, and you take it or leave it. For every item there are two futures: the best bag without it, and the best bag with it, which has less room left.

## How it works

Let `best[i][w]` be the most value using the first i items with weight limit w.

```text
best[0][w] = 0
best[i][w] = best[i-1][w]                                    if item i does not fit
best[i][w] = max(best[i-1][w], value + best[i-1][w-weight])  otherwise
```

Items (weight, value): (1, 1), (3, 4), (4, 5), (5, 7). Limit 7:

| Items used | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| first 1 | 0 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| first 2 | 0 | 1 | 1 | 4 | 5 | 5 | 5 | 5 |
| first 3 | 0 | 1 | 1 | 4 | 5 | 6 | 6 | 9 |
| first 4 | 0 | 1 | 1 | 4 | 5 | 7 | 8 | 9 |

The answer is 9, from weights 3 and 4.

**One row is enough.** Each row needs only the one before it. Go through the weights **from high to low**, so that `best[w - weight]` still belongs to the previous row. Going from low to high would allow the same item again, which is exactly the unbounded version.

**Fractional knapsack** allows parts of items. Then greedy is correct: sort by value per weight and take from the top. For the 0/1 version greedy fails. By ratio, the example takes (5, 7) and (1, 1) for a value of 8, but 9 is possible.

## Operations and complexity

| Version | Each item | Time | Method |
| --- | --- | --- | --- |
| 0/1 | at most once | O(n * W) | DP, weights downwards |
| unbounded | any number of times | O(n * W) | DP, weights upwards |
| bounded | at most c times | O(n * W * log c) | split c into powers of two |
| fractional | any part | O(n log n) | greedy |

O(n * W) is **pseudo-polynomial**. W needs only log2(W) bits to write down, so the time is exponential in the input length. The 0/1 problem is NP-hard.

## Implementation

```python
"""Knapsack: 0/1 with chosen items, 0/1 in one row, unbounded, and fractional."""


def knapsack_with_items(items, limit):
    """Return (best value, indices of the chosen items) for (weight, value) items."""
    best = [[0] * (limit + 1)]
    for weight, value in items:
        previous = best[-1]
        best.append([
            max(previous[room], previous[room - weight] + value) if weight <= room else previous[room]
            for room in range(limit + 1)
        ])
    chosen, room = [], limit
    for index in range(len(items) - 1, -1, -1):
        if best[index + 1][room] != best[index][room]:  # the value changed, so it was taken
            chosen.append(index)
            room -= items[index][0]
    return best[-1][limit], chosen[::-1]


def knapsack(items, limit):
    """Return the best value when each item is used at most once, in O(limit) space."""
    best = [0] * (limit + 1)
    for weight, value in items:
        for room in range(limit, weight - 1, -1):
            best[room] = max(best[room], best[room - weight] + value)
    return best[limit]


def unbounded_knapsack(items, limit):
    """Return the best value when each item can be used any number of times."""
    best = [0] * (limit + 1)
    for weight, value in items:
        for room in range(weight, limit + 1):
            best[room] = max(best[room], best[room - weight] + value)
    return best[limit]


def fractional_knapsack(items, limit):
    """Return the best value when parts of items are allowed."""
    total = 0
    for weight, value in sorted(items, key=lambda item: item[1] / item[0], reverse=True):
        taken = min(weight, limit)
        total += value * taken / weight
        limit -= taken
    return total


items = [(1, 1), (3, 4), (4, 5), (5, 7)]
assert knapsack_with_items(items, 7) == (9, [1, 2])
assert knapsack(items, 7) == 9
assert unbounded_knapsack(items, 7) == 9 and unbounded_knapsack(items, 10) == 14
assert fractional_knapsack([(10, 60), (20, 100), (30, 120)], 50) == 240
assert knapsack([(10, 60), (20, 100), (30, 120)], 50) == 220
```

## Variants

- **Subset sum**: is there a subset with sum exactly S? Store true or false. A bit set makes it very fast.
- **Partition**: can the items be split into two equal halves? Subset sum with S = total / 2.
- **Target sum**: put + or - before each number. It becomes subset sum with (total + target) / 2.
- **Counting ways**: add instead of taking the maximum.
- **Exactly full**: start all entries except `best[0]` at minus infinity.
- **Large W, small values**: use `least_weight[value]` as the state instead.
- **Small n, huge W**: meet in the middle, about O(2^(n/2)).

## When to use / signals in a problem

- Choose or skip each item under one limit, such as weight, budget or time.
- n up to about 100 and a limit up to about 10^5.
- "Can we reach exactly S?" or "split as evenly as possible".

## Pitfalls

- The wrong loop direction, which silently solves the other version.
- Using greedy for 0/1.
- Wrong order of loops when counting: items outside counts combinations, and amounts outside counts ordered sequences.
- Items of weight 0 in the unbounded version give unlimited value.

## Notes

For exams: explain why O(n * W) does not prove that P = NP. The input size grows with the number of digits of W, not with W itself.
