---
slug: bellman-ford
kind: concept
title: Bellman-Ford algorithm
summary: Finds shortest paths from one source with negative weights allowed, and detects negative cycles, in O(VE).
type: algorithm
aliases: [bellman-ford shortest path]
complexity:
  worst: {time: "O(V * E)", space: "O(V)"}
  best: {time: "O(E)", space: "O(V)"}
prerequisites: [graph-representation, dynamic-programming]
related: [dijkstra]
tags: [graphs, shortest-paths, dynamic-programming]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

Dijkstra trusts that the closest vertex is final. With negative edges, a longer start can still turn out cheaper. Bellman-Ford trusts nothing: it checks every edge again and again until no improvement is possible.

## How it works

1. Set the source distance to 0 and all others to infinity.
2. Relax every edge. Repeat this V - 1 times.
3. Relax every edge once more. If anything still improves, a negative cycle can be reached from the source.

**Why V - 1 rounds.** A shortest path without cycles has at most V - 1 edges. After round i, every shortest path with at most i edges is correct. This is dynamic programming over the number of edges.

For A->B 4, A->C 5, C->B -3, B->D 2, relaxing the edges in this order:

| Round | A | B | C | D |
| --- | --- | --- | --- | --- |
| start | 0 | inf | inf | inf |
| 1 | 0 | 2 | 5 | 6 |
| 2 | 0 | 2 | 5 | 4 |
| 3 | 0 | 2 | 5 | 4 |

In round 1 the edge order was A->B, A->C, B->D, C->B, so D first got 4 + 2 = 6 before B improved to 2. Dijkstra would settle B at 4 before C at 5, and would be wrong unless it reopened B.

## Operations and complexity

| Case | Time |
| --- | --- |
| worst | O(V * E), which is O(V^3) on dense graphs |
| best, stopping when a round changes nothing | O(E) |

Space is O(V).

## Implementation

```python
"""Bellman-Ford with early exit and negative cycle detection."""

import math


def bellman_ford(vertices, edges, source):
    """Return {vertex: distance}; raise ValueError if source reaches a negative cycle.

    edges is a list of (start, end, weight).
    """
    distance = {vertex: math.inf for vertex in vertices}
    distance[source] = 0
    for _ in range(len(distance)):
        changed = False
        for start, end, weight in edges:
            if distance[start] + weight < distance[end]:
                distance[end] = distance[start] + weight
                changed = True
        if not changed:
            return distance
    raise ValueError("a negative cycle is reachable from the source")


edges = [("A", "B", 4), ("A", "C", 5), ("B", "D", 2), ("C", "B", -3)]
assert bellman_ford("ABCD", edges, "A") == {"A": 0, "B": 2, "C": 5, "D": 4}
assert bellman_ford("ABCDE", edges, "A")["E"] == math.inf
try:
    bellman_ford("ABCD", edges + [("D", "C", -2)], "A")
    raise AssertionError("the cycle C, B, D has weight -3")
except ValueError:
    pass
```

The loop runs V times. If round V still changes something, there is a negative cycle.

## Variants

- **SPFA**: keeps a queue of vertices whose distance changed. Often faster, but still O(V * E) at worst.
- **At most k edges**: run exactly k rounds, reading from a copy of the previous round's distances.
- **Finding the cycle**: store previous vertices, take a vertex changed in the last round, step back V times to be inside the cycle, then follow it round.
- **Distance-vector routing**: the distributed version, used by the RIP protocol.
- **Johnson's algorithm**: uses it once to remove negative weights, then runs Dijkstra from each vertex.

## When to use / signals in a problem

- Negative weights: refunds, energy gained, currency exchange.
- "Is there a profitable loop?" For exchange rates, use weights -log(rate). A negative cycle then means a profit.
- Systems of constraints x - y <= c: each is an edge, and a solution exists exactly when there is no negative cycle.
- "At most k stops".

## Pitfalls

- In languages without a true infinity, adding a negative weight to a large number makes unreachable vertices look reachable. Check for infinity first.
- Only cycles reachable from the source are found. To find any cycle, start with all distances at 0.
- For "at most k edges", updating in place can use several edges in one round.
- An undirected negative edge is already a negative cycle, because it can be crossed back and forth.

## Notes

The order of edges changes how fast it converges, but not the result. In the best order, one round is enough. Exams ask how many rounds are needed at worst: V - 1, plus one to detect a negative cycle.
