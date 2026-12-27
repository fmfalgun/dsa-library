---
slug: maximum-flow
kind: concept
title: Maximum flow
summary: Finds the most that can be sent from a source to a sink through edges with limited capacity, and the matching minimum cut.
type: algorithm
aliases: [max flow, ford-fulkerson, edmonds-karp, min cut]
complexity:
  edmonds-karp: {time: "O(V * E^2)", space: "O(V^2)"}
  ford-fulkerson: {time: "O(E * F)", space: "O(V^2)"}
prerequisites: [breadth-first-search]
tags: [graphs]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

Water pipes of different widths join a reservoir to a city. How much water per second can arrive? Keep finding a route with spare room and send as much as its narrowest pipe allows. Sometimes you must redirect water that was already sent.

## How it works

A valid flow never exceeds an edge's capacity, and at every vertex except the source and sink, what comes in goes out.

**Residual graph.** For each edge it stores what can still change:

- forward: capacity still unused
- backward: flow that could be cancelled, equal to the flow already sent

**Ford-Fulkerson method**

1. Find a path from source to sink in the residual graph (an augmenting path).
2. Its bottleneck is the smallest residual capacity on it.
3. Subtract the bottleneck going forward and add it going backward.
4. Stop when there is no such path.

**Edmonds-Karp** is this method with BFS, so it always takes a path with the fewest edges.

For S->A 3, S->B 2, A->B 1, A->T 2, B->T 3:

| Path | Bottleneck | Total |
| --- | --- | --- |
| S, A, T | 2 | 2 |
| S, B, T | 2 | 4 |
| S, A, B, T | 1 | 5 |

**Why backward edges matter.** A path chosen early may block a better plan. Going backward along an edge cancels part of that choice, so no early decision is final.

**Max-flow min-cut theorem.** A cut splits the vertices into a source side and a sink side, and its capacity is the total of the edges from the first to the second. The maximum flow equals the minimum cut. When no augmenting path is left, the vertices still reachable from the source form the source side of a minimum cut. In the example, no vertex can be reached from S any more, so the cut is S->A and S->B with capacity 3 + 2 = 5.

## Operations and complexity

| Algorithm | Time |
| --- | --- |
| Ford-Fulkerson, whole-number capacities | O(E * F), where F is the maximum flow |
| Edmonds-Karp | O(V * E^2) |
| Dinic | O(V^2 * E), and O(E sqrt(V)) for bipartite matching |
| Push-relabel | O(V^2 * E) or O(V^3), depending on the version |

## Implementation

```python
"""Edmonds-Karp maximum flow, returning the flow value and a minimum cut."""

from collections import deque


def search_residual(residual, source):
    """Return {vertex: previous vertex} for everything reachable with spare capacity."""
    came_from = {source: None}
    waiting = deque([source])
    while waiting:
        vertex = waiting.popleft()
        for neighbour, spare in residual[vertex].items():
            if spare > 0 and neighbour not in came_from:
                came_from[neighbour] = vertex
                waiting.append(neighbour)
    return came_from


def push_along_path(residual, came_from, sink):
    """Send the bottleneck along the found path and return its size."""
    steps, vertex = [], sink
    while came_from[vertex] is not None:
        steps.append((came_from[vertex], vertex))
        vertex = came_from[vertex]
    bottleneck = min(residual[start][end] for start, end in steps)
    for start, end in steps:
        residual[start][end] -= bottleneck
        residual[end][start] += bottleneck
    return bottleneck


def maximum_flow(vertices, edges, source, sink):
    """Return (flow value, source side of a minimum cut).

    edges is a list of (start, end, capacity).
    """
    residual = {vertex: {} for vertex in vertices}
    for start, end, capacity in edges:
        residual[start][end] = residual[start].get(end, 0) + capacity
        residual[end].setdefault(start, 0)
    total = 0
    while True:
        came_from = search_residual(residual, source)
        if sink not in came_from:
            return total, set(came_from)
        total += push_along_path(residual, came_from, sink)


pipes = [("S", "A", 3), ("S", "B", 2), ("A", "B", 1), ("A", "T", 2), ("B", "T", 3)]
assert maximum_flow("SABT", pipes, "S", "T") == (5, {"S"})

# Bipartite matching: workers 1 and 2, jobs x and y; worker 1 can do only x.
matching = [("S", "1", 1), ("S", "2", 1), ("1", "x", 1), ("2", "x", 1), ("2", "y", 1), ("x", "T", 1), ("y", "T", 1)]
assert maximum_flow("S12xyT", matching, "S", "T")[0] == 2
```

## Variants

- **Bipartite matching**: connect the source to one side and the other side to the sink, all with capacity 1.
- **Several sources or sinks**: add one super source or super sink with unlimited capacity.
- **Vertex capacities**: split a vertex into an in-part and an out-part joined by an edge with that capacity.
- **Edge-disjoint paths**: set all capacities to 1. The flow is the number of such paths.
- **Minimum-cost flow**: also gives each unit of flow a price.

## When to use / signals in a problem

- Assigning people to jobs, or seats to guests with limits.
- "Fewest edges to remove to separate s from t": minimum cut.
- Choosing a set of items with penalties for separating related ones.
- Throughput of networks, traffic and supply chains.

## Pitfalls

- Leaving out backward edges. The result can then be too small.
- Overwriting capacity when two edges join the same pair. Add them.
- Ford-Fulkerson with poorly chosen paths can take F rounds, and may never finish with irrational capacities.
- For the minimum cut, search the final residual graph, not the original.

## Notes

If all capacities are whole numbers, some maximum flow uses only whole numbers. This is why matching by flow works. In a bipartite graph, the size of the largest matching equals the size of the smallest vertex cover (Konig's theorem), which follows from max-flow min-cut.
