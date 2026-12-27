---
slug: breadth-first-search
kind: concept
title: Breadth-first search
summary: Explores a graph level by level with a queue, which finds shortest paths when all edges cost the same.
type: algorithm
aliases: [bfs]
complexity:
  adjacency-list: {time: "O(V + E)", space: "O(V)"}
  adjacency-matrix: {time: "O(V^2)", space: "O(V)"}
prerequisites: [graph-representation, queue]
tags: [graphs, shortest-paths, searching]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

Drop a stone in water. The ripple reaches everything 1 metre away, then everything 2 metres away. BFS spreads through a graph like this: first all neighbours, then the neighbours of those.

## How it works

1. Mark the start as visited, with distance 0, and put it in a queue.
2. Take the front vertex.
3. For each unvisited neighbour: mark it, set its distance to one more, remember where you came from, and add it to the queue.
4. Repeat until the queue is empty.

For edges 0-1, 0-2, 1-3, 2-3, 3-4, starting at 0:

| Vertex taken | Newly added | Queue after |
| --- | --- | --- |
| 0 | 1, 2 (distance 1) | 1, 2 |
| 1 | 3 (distance 2) | 2, 3 |
| 2 | none | 3 |
| 3 | 4 (distance 3) | 4 |
| 4 | none | empty |

**Why it finds shortest paths.** The queue always holds vertices of at most two neighbouring distances, d and then d + 1. So vertices leave the queue in order of distance, and a vertex is first reached along a path with the fewest edges.

**Rebuilding the path**: follow the remembered parents back from the target, then reverse.

## Operations and complexity

Each vertex enters the queue once, and each edge is checked once (directed) or twice (undirected). So O(V + E) with an adjacency list, or O(V^2) with a matrix. The queue and the visited record need O(V).

## Implementation

```python
"""Breadth-first search: shortest path by number of edges, and multi-source distances."""

from collections import deque


def shortest_path(neighbours, start, target):
    """Return the vertices of a path with the fewest edges, or None if unreachable."""
    came_from = {start: None}  # also serves as the visited record
    waiting = deque([start])
    while waiting:
        vertex = waiting.popleft()
        if vertex == target:
            return trace_back(came_from, target)
        for neighbour in neighbours[vertex]:
            if neighbour not in came_from:
                came_from[neighbour] = vertex
                waiting.append(neighbour)
    return None


def trace_back(came_from, target):
    """Return the path from the start to target using the recorded parents."""
    path = []
    vertex = target
    while vertex is not None:
        path.append(vertex)
        vertex = came_from[vertex]
    return path[::-1]


def distances_from(neighbours, sources):
    """Return {vertex: edges to the nearest source} for every reachable vertex."""
    distance = {source: 0 for source in sources}
    waiting = deque(sources)
    while waiting:
        vertex = waiting.popleft()
        for neighbour in neighbours[vertex]:
            if neighbour not in distance:
                distance[neighbour] = distance[vertex] + 1
                waiting.append(neighbour)
    return distance


graph = {0: [1, 2], 1: [0, 3], 2: [0, 3], 3: [1, 2, 4], 4: [3], 5: []}
assert shortest_path(graph, 0, 4) == [0, 1, 3, 4]
assert shortest_path(graph, 0, 5) is None
assert distances_from(graph, [0]) == {0: 0, 1: 1, 2: 1, 3: 2, 4: 3}
assert distances_from(graph, [0, 4])[3] == 1
```

## Variants

- **Multi-source**: start with several vertices in the queue, for "distance to the nearest X".
- **0-1 BFS**: edge weights are only 0 or 1. Use a deque: weight 0 goes to the front, weight 1 to the back.
- **Bidirectional**: search from both ends and stop when they meet. Much faster in large graphs.
- **On grids**: neighbours are the 4 or 8 cells around.
- **On states**: vertices are puzzle positions or words, created as needed.
- **Level by level**: process `len(queue)` items per round when you need to know where a level ends.

## When to use / signals in a problem

- "Fewest steps", "minimum moves", "nearest", with equal costs.
- Spreading processes: fire, infection, rotting oranges.
- Checking whether a graph is bipartite: colour the levels alternately and look for an edge within one colour.
- With different edge weights, use Dijkstra.

## Pitfalls

- Marking a vertex as visited when it leaves the queue instead of when it enters. The same vertex is then queued many times.
- `list.pop(0)` instead of `deque.popleft()`.
- Covering only one component. Loop over all vertices if the graph may be disconnected.
- Leaving part of the state out of the visited record, such as keys held or walls broken.

## Notes

In an undirected graph, every edge joins vertices whose BFS distances differ by at most 1. Exams use this to rule out impossible level assignments.
