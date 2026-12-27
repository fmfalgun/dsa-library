---
slug: prim
kind: concept
title: Prim's algorithm
summary: Grows a minimum spanning tree from one vertex by always adding the lightest edge that reaches a new vertex.
type: algorithm
aliases: [prim minimum spanning tree]
complexity:
  binary-heap: {time: "O(E log V)", space: "O(V + E)"}
  array: {time: "O(V^2)", space: "O(V)"}
  fibonacci-heap: {time: "O(E + V log V)", space: "O(V)"}
prerequisites: [graph-representation, heap, greedy]
related: [kruskal, dijkstra]
tags: [graphs, greedy, heaps]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

A town starts with one house connected to power. At each step, connect the house that is cheapest to reach from any house that already has power.

## How it works

1. Start with any vertex in the tree.
2. Among all edges from the tree to a vertex outside it, take the lightest.
3. Add that vertex, and consider its edges too.
4. Repeat until all vertices are in.

For edges A-B 1, B-C 2, A-C 3, C-D 4, B-D 5, starting at A:

| Added | Edge | Total | Edges now waiting |
| --- | --- | --- | --- |
| A | none | 0 | A-B 1, A-C 3 |
| B | A-B 1 | 1 | B-C 2, A-C 3, B-D 5 |
| C | B-C 2 | 3 | A-C 3 (outdated), C-D 4, B-D 5 |
| D | C-D 4 | 7 | done |

**Why it is correct.** The vertices in the tree and those outside form a cut. By the cut property (explained in kruskal), the lightest edge across it is always safe to add.

**Difference from Dijkstra.** The code is almost the same, but the priority is not. Prim uses the weight of the single edge. Dijkstra uses the whole distance from the source.

## Operations and complexity

| Priority queue | Time | Best for |
| --- | --- | --- |
| plain array | O(V^2) | dense graphs, adjacency matrix |
| binary heap | O(E log V) | sparse graphs |
| Fibonacci heap | O(E + V log V) | theory |

For a dense graph with E close to V^2, the array version's O(V^2) beats the heap's O(V^2 log V).

## Implementation

```python
"""Prim's minimum spanning tree with a binary heap."""

import heapq


def prim(neighbours, start):
    """Return (total weight, chosen edges) of a minimum spanning tree.

    neighbours maps each vertex to a list of (neighbour, weight), with every
    edge stored in both directions. Raise ValueError if the graph is not connected.
    """
    in_tree = {start}
    chosen, total = [], 0
    waiting = [(weight, start, neighbour) for neighbour, weight in neighbours[start]]
    heapq.heapify(waiting)
    while waiting and len(in_tree) < len(neighbours):
        weight, inside, added = heapq.heappop(waiting)
        if added in in_tree:
            continue  # an outdated entry
        in_tree.add(added)
        chosen.append((inside, added, weight))
        total += weight
        for neighbour, next_weight in neighbours[added]:
            if neighbour not in in_tree:
                heapq.heappush(waiting, (next_weight, added, neighbour))
    if len(in_tree) != len(neighbours):
        raise ValueError("the graph is not connected")
    return total, chosen


graph = {
    "A": [("B", 1), ("C", 3)],
    "B": [("A", 1), ("C", 2), ("D", 5)],
    "C": [("A", 3), ("B", 2), ("D", 4)],
    "D": [("B", 5), ("C", 4)],
}
assert prim(graph, "A") == (7, [("A", "B", 1), ("B", "C", 2), ("C", "D", 4)])
assert prim(graph, "D")[0] == 7  # the total does not depend on the start
```

This is the lazy version, whose heap can hold O(E) edges. The eager version keeps one entry per vertex outside the tree and lowers its key.

## Variants

- **Array version**: keep the cheapest link for each outside vertex and scan for the minimum. Simple, and best for complete graphs, such as points in a plane.
- **Eager version**: an indexed heap with decrease-key.
- **Spanning forest**: restart from each vertex that is not yet covered.

## When to use / signals in a problem

- Minimum cost to connect everything, with a dense graph or an adjacency structure.
- Points where every pair can be connected: compute weights when needed and use the O(V^2) array version.
- For a sparse edge list, Kruskal is usually simpler.

## Pitfalls

- Adding the total distance to the priority. That turns it into Dijkstra and gives a shortest path tree.
- Counting the weight of an outdated entry before checking whether the vertex is already in the tree.
- Storing undirected edges in one direction only.
- Assuming the graph is connected.

## Notes

Exams may ask which edge order is possible for Prim and which for Kruskal. In Prim, every chosen edge must touch the current tree. In Kruskal, weights never decrease, but the chosen edges may be in separate pieces.
