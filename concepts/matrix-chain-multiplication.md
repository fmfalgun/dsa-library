---
slug: matrix-chain-multiplication
kind: concept
title: Matrix chain multiplication
summary: Finds the order of multiplying a chain of matrices with the fewest scalar multiplications; the model for interval DP.
type: algorithm
aliases: [interval dp, optimal parenthesization]
complexity:
  best-order: {time: "O(n^3)", space: "O(n^2)"}
prerequisites: [dynamic-programming]
tags: [dynamic-programming, matrices]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

Matrix multiplication gives the same result for (AB)C and A(BC), but the work can be very different. With A 10x30, B 30x5 and C 5x60:

- (AB)C costs 10 * 30 * 5 + 10 * 5 * 60 = 1500 + 3000 = 4500
- A(BC) costs 30 * 5 * 60 + 10 * 30 * 60 = 9000 + 18000 = 27000

This algorithm finds the cheapest brackets before multiplying anything.

## How it works

Multiplying a p x q matrix by a q x r matrix costs p * q * r. For n matrices, let matrix i have size `d[i] x d[i+1]`, counting from 0.

Look at the **last** multiplication. It joins a left part i..k with a right part k+1..j. Both parts must be done in their own best way:

```text
cost[i][i] = 0
cost[i][j] = min over k from i to j-1 of
             cost[i][k] + cost[k+1][j] + d[i] * d[k+1] * d[j+1]
```

Fill the table by length: first all chains of 2 matrices, then 3, and so on. Then the shorter parts are always ready.

For d = `[10, 30, 5, 60]`, matrices A, B, C:

| Chain | Cost | Split |
| --- | --- | --- |
| AB | 1500 | |
| BC | 9000 | |
| ABC | min(0 + 9000 + 18000, 1500 + 0 + 3000) = 4500 | after B |

## Operations and complexity

There are n(n + 1)/2 chains with up to n - 1 splits each: O(n^3) time and O(n^2) space.

Without a table, the number of ways to place brackets is the Catalan number C(2(n-1), n-1) / n, which grows exponentially: 1, 2, 5, 14 for n = 2 to 5.

## Implementation

```python
"""Matrix chain order by interval dynamic programming."""


def best_split(costs, sizes, first, last):
    """Return (cost, split) of the cheapest way to multiply matrices first .. last."""
    return min(
        (costs[first][split] + costs[split + 1][last] + sizes[first] * sizes[split + 1] * sizes[last + 1], split)
        for split in range(first, last)
    )


def matrix_chain(sizes):
    """Return (fewest scalar multiplications, bracketed order).

    Matrix i has sizes[i] rows and sizes[i + 1] columns; matrices are named A, B, C and so on.
    """
    count = len(sizes) - 1
    costs = [[0] * count for _ in range(count)]
    splits = [[0] * count for _ in range(count)]
    for length in range(2, count + 1):
        for first in range(count - length + 1):
            last = first + length - 1
            costs[first][last], splits[first][last] = best_split(costs, sizes, first, last)

    def brackets(first, last):
        """Return the best order for matrices first .. last as text."""
        if first == last:
            return chr(ord("A") + first)
        split = splits[first][last]
        return f"({brackets(first, split)}{brackets(split + 1, last)})"

    return costs[0][count - 1], brackets(0, count - 1)


assert matrix_chain([10, 30, 5, 60]) == (4500, "((AB)C)")
assert matrix_chain([30, 35, 15, 5, 10, 20, 25]) == (15125, "((A(BC))((DE)F))")
assert matrix_chain([4, 7]) == (0, "A")
```

## Variants

The same pattern, "solve every interval by trying every split", solves:

| Problem | Meaning of a split |
| --- | --- |
| burst balloons | the balloon burst last in the interval |
| merging neighbouring piles of stones | the last merge |
| cutting a stick | the first cut in the interval |
| cheapest triangulation of a polygon | the third corner of a triangle |
| optimal binary search tree | the root of the interval |
| parsing a sentence (CYK) | where a grammar rule divides the text |

Some of these can be reduced to O(n^2) with Knuth's optimisation. Matrix chains also have a more complicated O(n log n) algorithm.

## When to use / signals in a problem

- A row of items that are joined or split, where the order changes the cost.
- "Place brackets", "last item removed", "merge neighbours".
- n up to about 400 or 500.

## Pitfalls

- Filling row by row from the top. The shorter intervals below are then not ready. Go by length, or let i run downwards.
- n matrices have n + 1 sizes.
- Greedy choices, such as doing the cheapest product first, are not always best.
- For balloons, thinking about the first one burst. The two sides are independent only when you look at the last one.

## Notes

Exams usually give four matrices. Work through lengths 2, 3 and 4: that is 3 + 2 + 1 = 6 cells and 10 products to compare.
