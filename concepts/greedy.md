---
slug: greedy
kind: concept
title: Greedy algorithms
summary: Build a solution by repeatedly taking the locally best choice, valid only when that choice is provably safe.
type: paradigm
aliases: [greedy approach, greedy choice]
tags: [greedy, proofs]
status: draft
show_on: [portfolio]
created: 2026-11-18
updated: 2026-12-27
---

## Intuition

At each step commit to the choice that looks best right now and never revisit it. It is fast and simple, but only correct when a local best is always part of some global best.

## How it works

1. Find a rule that ranks the choices.
2. Take the best choice that is still allowed.
3. Never undo it. Repeat on what is left.

**Two properties make it correct**

- **Greedy choice property**: some best solution starts with the greedy choice.
- **Optimal substructure**: after that choice, the rest is a smaller problem of the same kind.

**Exchange argument**, the usual proof: take any best solution. Show that swapping its first difference for the greedy choice does not make it worse. Repeat until it is the greedy solution.

**Stays ahead**, the other common proof: show that after each step, greedy is at least as good as any other solution at that point.

**Worked example: jump game.** Each number is the longest jump from that position. Can you reach the end, and in how few jumps? For `[2, 3, 1, 1, 4]`: with one jump you can reach up to position 2. From positions 1 and 2, you can reach up to position 4. So 2 jumps are enough. Only the farthest reachable position matters, never which exact path was used.

## Operations and complexity

| Algorithm | Greedy rule | Time |
| --- | --- | --- |
| activity selection | earliest end | O(n log n) |
| fractional knapsack | highest value per weight | O(n log n) |
| Huffman coding | join the two rarest | O(k log k) |
| Kruskal | lightest edge that closes no cycle | O(E log E) |
| Prim | lightest edge that leaves the tree | O(E log V) |
| Dijkstra | closest unsettled vertex | O((V + E) log V) |
| jump game | farthest reach | O(n) |

The cost is usually a sort or a heap. The choices themselves are cheap.

## Implementation

```python
"""Two linear greedy algorithms, and a brute-force check of one of them."""

import math


def fewest_jumps(longest_jumps):
    """Return the fewest jumps from the first to the last position, or None if unreachable."""
    jumps = current_end = farthest = 0
    for position, longest in enumerate(longest_jumps[:-1]):
        farthest = max(farthest, position + longest)
        if position == current_end:  # everything reachable with this many jumps is used up
            if farthest == position:
                return None
            jumps += 1
            current_end = farthest
    return jumps


def children_content(needs, cookies):
    """Return how many children can get one cookie at least as large as their need."""
    waiting = sorted(needs)
    satisfied = 0
    for cookie in sorted(cookies):
        if satisfied < len(waiting) and cookie >= waiting[satisfied]:
            satisfied += 1
    return satisfied


def fewest_jumps_checked(longest_jumps):
    """Return the same answer as fewest_jumps by trying every jump, in O(n^2)."""
    best = [0] + [math.inf] * (len(longest_jumps) - 1)
    for position, longest in enumerate(longest_jumps):
        for target in range(position + 1, min(position + longest, len(best) - 1) + 1):
            best[target] = min(best[target], best[position] + 1)
    return None if best[-1] == math.inf else best[-1]


for sample in ([2, 3, 1, 1, 4], [3, 2, 1, 0, 4], [0], [1, 1, 1], [5, 0, 0, 0]):
    assert fewest_jumps(sample) == fewest_jumps_checked(sample)
assert fewest_jumps([2, 3, 1, 1, 4]) == 2
assert children_content([1, 2, 3], [1, 1]) == 1
```

Comparing with a slow but certain solution on small inputs, as done here, is the quickest way to find out that a greedy rule is wrong.

## Variants

- **Sort and scan**: activity selection, fractional knapsack.
- **Heap based**: Huffman, Prim, Dijkstra, merging ropes.
- **Greedy with regret**: take a choice now, but keep it in a heap so that it can be swapped later. Used for scheduling jobs with deadlines.
- **Approximation**: greedy is sometimes not optimal but provably close. For set cover, it is within a factor of about ln(n).
- **Matroids**: the structure for which greedy always works. Spanning trees are the best known example.

## When to use / signals in a problem

An optimization problem where a sort order or priority queue suggests an obvious next choice. If you cannot prove the choice safe, suspect `dynamic-programming`.

## Pitfalls

- Trusting a rule because it works on the examples. Look for a counter-example with 3 or 4 items first.
- Sorting by the wrong key. Several keys often look reasonable.
- 0/1 knapsack and general coin systems: greedy fails on both.
- Wrong handling of ties.

## Notes

Greedy looks at one choice per step, and dynamic programming looks at all of them. If you cannot prove the choice safe, start with dynamic programming, and see whether the winning choice always follows a simple rule.
