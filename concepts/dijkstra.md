---
slug: dijkstra
kind: concept
title: Dijkstra's algorithm
summary: Finds shortest paths from one source when edge weights are not negative, always settling the closest vertex next.
type: algorithm
aliases: [dijkstra shortest path]
complexity:
  binary-heap: {time: "O((V + E) log V)", space: "O(V + E)"}
  array: {time: "O(V^2)", space: "O(V)"}
  fibonacci-heap: {time: "O(E + V log V)", space: "O(V)"}
prerequisites: [graph-representation, heap, greedy]
related: [breadth-first-search]
tags: [graphs, shortest-paths, greedy, heaps]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

Water flows from the source through pipes, where a pipe's length is the edge weight. The water reaches each place by the shortest way first. Dijkstra processes places in the order in which the water arrives.

## How it works

Keep the best known distance for each vertex: 0 for the source and infinity for the others.

1. Take the unsettled vertex with the smallest distance. It is now settled, so its distance is final.
2. **Relax** each outgoing edge: if `distance[u] + weight < distance[v]`, update `distance[v]`.
3. Repeat until nothing reachable is left.

For A->B 4, A->C 1, C->B 2, B->D 1, C->D 5, from A:

| Settled | A | B | C | D |
| --- | --- | --- | --- | --- |
| start | 0 | inf | inf | inf |
| A | 0 | 4 | 1 | inf |
| C (1) | 0 | 3 | 1 | 6 |
| B (3) | 0 | 3 | 1 | 4 |
| D (4) | 0 | 3 | 1 | 4 |

The shortest path to D is A, C, B, D with length 4.

**Why it is correct.** Let u be the unsettled vertex with the smallest distance. Any other path to u must leave the settled part through some unsettled vertex x, whose distance is at least as large. The rest of the path cannot be negative, so it cannot be shorter. This is exactly the step that negative edges break.

**Lazy deletion.** Python's `heapq` cannot change a key. So push a new entry on each improvement, and skip an entry when it is popped if a shorter distance is already known.

## Operations and complexity

| Priority queue | Time | Best for |
| --- | --- | --- |
| plain array | O(V^2 + E) = O(V^2) | dense graphs |
| binary heap | O((V + E) log V) | sparse graphs |
| Fibonacci heap | O(E + V log V) | theory |

With lazy deletion the heap can hold O(E) entries. Because log E <= 2 log V, the time bound does not change.

## Implementation

```python
"""Dijkstra's algorithm with a binary heap and path recovery."""

import heapq
import math


def dijkstra(neighbours, source):
    """Return ({vertex: distance}, {vertex: previous vertex}) from source.

    neighbours maps each vertex to a list of (target, weight), weight >= 0.
    """
    distance = {vertex: math.inf for vertex in neighbours}
    previous = {}
    distance[source] = 0
    waiting = [(0, source)]
    while waiting:
        reached, vertex = heapq.heappop(waiting)
        if reached > distance[vertex]:
            continue  # an outdated entry
        for target, weight in neighbours[vertex]:
            candidate = reached + weight
            if candidate < distance[target]:
                distance[target] = candidate
                previous[target] = vertex
                heapq.heappush(waiting, (candidate, target))
    return distance, previous


def path_to(previous, source, target):
    """Return the vertices from source to target, or None if target was not reached."""
    path = [target]
    while path[-1] != source:
        if path[-1] not in previous:
            return None
        path.append(previous[path[-1]])
    return path[::-1]


graph = {"A": [("B", 4), ("C", 1)], "B": [("D", 1)], "C": [("B", 2), ("D", 5)], "D": [], "E": []}
distance, previous = dijkstra(graph, "A")
assert distance == {"A": 0, "B": 3, "C": 1, "D": 4, "E": math.inf}
assert path_to(previous, "A", "D") == ["A", "C", "B", "D"]
assert path_to(previous, "A", "E") is None
```

## Variants

- **Stop early**: end when the target is settled (popped), not when it is first seen.
- **A-star search**: adds an estimate of the remaining distance to the priority. Common for maps and games.
- **Bidirectional**: search from both ends.
- **0-1 BFS**: a deque replaces the heap when weights are only 0 or 1.
- **Other costs**: works whenever extending a path never improves it, such as the widest path or the smallest maximum edge.
- **All sources**: run it V times on sparse graphs, or use Floyd-Warshall on dense ones.

## When to use / signals in a problem

- "Cheapest", "fastest" or "shortest" with weights that are not negative.
- Road maps, network routing (OSPF uses it), minimum effort paths.
- Equal weights: BFS is simpler. Negative weights: Bellman-Ford. DAG: topological order.

## Pitfalls

- Negative edges give wrong answers without any warning, even with no negative cycle.
- Adding a constant to all weights to remove negatives does not work, because it punishes paths with more edges.
- Forgetting to skip outdated heap entries, which can make it much slower.
- Putting (vertex, distance) in the heap instead of (distance, vertex).
- Stopping when the target is first added to the heap.

## Notes

The previous-vertex links form a shortest path tree. It is not necessarily a minimum spanning tree: the first minimises each distance from the source, and the second minimises the total weight. If all weights are multiplied by a positive constant, the shortest paths stay the same. If a constant is added, they may change.
