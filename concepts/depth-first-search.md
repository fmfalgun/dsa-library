---
slug: depth-first-search
kind: concept
title: Depth-first search
summary: Follows one path as deep as possible before backing up; the basis for cycle detection, ordering and connectivity.
type: algorithm
aliases: [dfs]
complexity:
  adjacency-list: {time: "O(V + E)", space: "O(V)"}
  adjacency-matrix: {time: "O(V^2)", space: "O(V)"}
prerequisites: [graph-representation, recursion, stack]
related: [breadth-first-search]
tags: [graphs, recursion, searching]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

Exploring a maze: keep walking until you hit a dead end, return to the last junction, and try the next way. Chalk marks stop you from going round in circles.

## How it works

1. Mark the vertex as visited.
2. For each unvisited neighbour, search from it before looking at the next neighbour.
3. When no neighbour is left, the vertex is finished, and you go back.

**Three states** make DFS powerful:

| State | Meaning |
| --- | --- |
| new | not seen yet |
| active | started but not finished, so it is on the current path |
| finished | everything reachable from it is done |

**Edge types in a directed graph**, decided when the edge u -> v is looked at:

| Type | v is |
| --- | --- |
| tree edge | new |
| back edge | active, so there is a cycle |
| forward edge | finished, and started after u |
| cross edge | finished, and started before u |

An undirected DFS has only tree edges and back edges.

**Times.** Give each vertex an entry and exit time. The intervals of two vertices are either nested, meaning one is an ancestor of the other, or completely separate. They never partly overlap.

## Operations and complexity

Each vertex is started once and each edge checked once or twice: O(V + E) with an adjacency list. The stack can hold O(V) vertices on a long path.

## Implementation

```python
"""Depth-first search: iterative visit order, components, and directed cycle detection."""

NEW, ACTIVE, FINISHED = range(3)


def visit_order(neighbours, start):
    """Return the vertices reachable from start in depth-first order, without recursion."""
    visited, order, waiting = set(), [], [start]
    while waiting:
        vertex = waiting.pop()
        if vertex in visited:
            continue
        visited.add(vertex)
        order.append(vertex)
        waiting.extend(reversed(neighbours[vertex]))  # so the first neighbour is popped first
    return order


def connected_components(neighbours):
    """Return a list of vertex sets, one per component of an undirected graph."""
    components, seen = [], set()
    for vertex in neighbours:
        if vertex not in seen:
            component = set(visit_order(neighbours, vertex))
            components.append(component)
            seen |= component
    return components


def has_directed_cycle(neighbours):
    """Return whether the directed graph contains a cycle."""
    state = {vertex: NEW for vertex in neighbours}

    def reaches_active(vertex):
        """Search from vertex; return whether an edge to an active vertex is found."""
        state[vertex] = ACTIVE
        for neighbour in neighbours[vertex]:
            if state[neighbour] == ACTIVE:
                return True
            if state[neighbour] == NEW and reaches_active(neighbour):
                return True
        state[vertex] = FINISHED
        return False

    return any(state[vertex] == NEW and reaches_active(vertex) for vertex in neighbours)


graph = {0: [1, 2], 1: [0, 3], 2: [0, 3], 3: [1, 2], 4: [5], 5: [4]}
assert visit_order(graph, 0) == [0, 1, 3, 2]
assert connected_components(graph) == [{0, 1, 2, 3}, {4, 5}]
assert has_directed_cycle({0: [1], 1: [2], 2: [0]})
assert not has_directed_cycle({0: [1, 2], 1: [3], 2: [3], 3: []})
```

## Variants

- **Topological sort**: reverse order of finishing times.
- **Strongly connected components**: Kosaraju and Tarjan.
- **Bridges and articulation points**: track the earliest vertex each subtree can reach.
- **Flood fill**: DFS on a grid.
- **Iterative deepening**: DFS with a growing depth limit. Finds shortest paths using little memory.
- **Backtracking**: DFS over choices, undoing each one on the way back.

## When to use / signals in a problem

- Reachability, components, cycles, dependencies.
- Exploring every path or arrangement.
- Problems on subtrees.
- Not for shortest paths. Use BFS or Dijkstra.

## Pitfalls

- Python's recursion limit, on graphs with long paths. Use an explicit stack.
- In an undirected graph, the edge back to the parent is not a cycle. Skip it once.
- Two states are not enough for directed cycles: reaching a finished vertex is not a cycle, as the last assertion shows.
- Pushing all neighbours on a stack and marking them at once gives an order that is not depth-first. Mark when popping, as above.

## Notes

The total cost over all components is still O(V + E), not multiplied by the number of components. The number of times DFS restarts equals the number of components in an undirected graph, but not the number of strongly connected components in a directed one.
