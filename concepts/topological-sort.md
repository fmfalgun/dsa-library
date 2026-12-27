---
slug: topological-sort
kind: concept
title: Topological sort
summary: Orders the vertices of a directed acyclic graph so that every edge points forward; possible only without cycles.
type: algorithm
aliases: [topological ordering, kahn's algorithm]
complexity:
  sort: {time: "O(V + E)", space: "O(V)"}
prerequisites: [depth-first-search, queue]
tags: [graphs]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

Socks go on before shoes, and trousers before a belt. A topological order is any order of getting dressed that respects all such rules. If socks needed shoes and shoes needed socks, no order would exist.

## How it works

**Kahn's algorithm** works from the front. The in-degree of a vertex is the number of its unmet requirements.

1. Count the in-degree of every vertex.
2. Put all vertices with in-degree 0 in a queue.
3. Take one, output it, and reduce the in-degree of each vertex it points to. Any that reach 0 join the queue.
4. If fewer than V vertices were output, the rest contain or depend on a cycle.

For edges 0->1, 0->2, 1->3, 2->3, 3->4:

| Output | In-degrees that change | Queue after |
| --- | --- | --- |
| 0 | 1 becomes 0, 2 becomes 0 | 1, 2 |
| 1 | 3 becomes 1 | 2 |
| 2 | 3 becomes 0 | 3 |
| 3 | 4 becomes 0 | 4 |
| 4 | none | empty |

**DFS method**: run DFS and write each vertex down when it finishes. The reverse of that list is a topological order. For an edge u -> v without cycles, v always finishes before u, so u comes first after reversing.

**Why an acyclic graph always has a start.** If every vertex had an incoming edge, you could walk backwards for ever. With finitely many vertices you would repeat one, which is a cycle.

## Operations and complexity

Both methods visit each vertex and edge once: O(V + E) time and O(V) extra space. With a heap instead of a queue, to get the smallest order alphabetically, it is O((V + E) log V) at most.

## Implementation

```python
"""Topological sort by Kahn's algorithm, and longest path in a DAG."""

from collections import deque


def topological_order(neighbours):
    """Return the vertices in topological order; raise ValueError if there is a cycle."""
    in_degree = {vertex: 0 for vertex in neighbours}
    for targets in neighbours.values():
        for target in targets:
            in_degree[target] += 1

    ready = deque(vertex for vertex, degree in in_degree.items() if degree == 0)
    order = []
    while ready:
        vertex = ready.popleft()
        order.append(vertex)
        for target in neighbours[vertex]:
            in_degree[target] -= 1
            if in_degree[target] == 0:
                ready.append(target)
    if len(order) != len(neighbours):
        raise ValueError("the graph has a cycle")
    return order


def longest_path_length(neighbours):
    """Return the number of edges on the longest path of a DAG."""
    longest = {vertex: 0 for vertex in neighbours}
    for vertex in topological_order(neighbours):
        for target in neighbours[vertex]:
            longest[target] = max(longest[target], longest[vertex] + 1)
    return max(longest.values(), default=0)


graph = {0: [1, 2], 1: [3], 2: [3], 3: [4], 4: []}
assert topological_order(graph) == [0, 1, 2, 3, 4]
assert longest_path_length(graph) == 3
try:
    topological_order({0: [1], 1: [0]})
    raise AssertionError("a cycle should be reported")
except ValueError:
    pass
```

Python's standard library has `graphlib.TopologicalSorter`.

## Variants

- **Smallest order**: use a min-heap for the ready vertices.
- **Parallel levels**: everything in the queue at the same time can run together. The number of rounds is the longest path in vertices.
- **All orders**: backtrack over every ready vertex.
- **Shortest or longest paths in a DAG**: process in topological order, O(V + E), and negative weights are fine.

## When to use / signals in a problem

- Prerequisites, build systems, package installation, spreadsheet formulas, task scheduling.
- "Is it possible to finish everything?" is cycle detection.
- Dynamic programming on a DAG needs this order.

## Pitfalls

- Reversing the edges. "A depends on B" is the edge B -> A.
- Forgetting vertices with no edges.
- Not checking the output length, so cycles go unnoticed.
- Expecting only one answer.

## Notes

The order is unique exactly when each vertex in it has an edge to the next one, which means the DAG has a path through all vertices. In Kahn's algorithm, the queue then never holds more than one vertex. Exams often ask for the number of valid orders: count the choices at each step.
