---
slug: bridges-and-articulation-points
kind: concept
title: Bridges and articulation points
summary: Finds the edges and vertices whose removal disconnects an undirected graph, with a single depth-first search.
type: algorithm
aliases: [cut edges, cut vertices, critical connections]
complexity:
  find-all: {time: "O(V + E)", space: "O(V)"}
prerequisites: [depth-first-search]
related: [strongly-connected-components]
tags: [graphs]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

Some roads are the only link between two parts of a country. If one closes, the parts are cut off. Such a road is a **bridge**. A town that all traffic must pass through is an **articulation point**. In a network, these are the single points of failure.

## How it works

Run a DFS and give each vertex two numbers:

- `entry`: when it was first visited.
- `low`: the smallest entry number that can be reached from its subtree using at most one back edge.

For a vertex v:

- edge to a new vertex c: search c, then `low[v] = min(low[v], low[c])`
- edge to a visited vertex w, other than the edge to the parent: `low[v] = min(low[v], entry[w])`

**The rules**, for a tree edge v - c where c is the child:

| Found | Condition | Meaning |
| --- | --- | --- |
| bridge v - c | low[c] > entry[v] | c's subtree cannot reach v or higher any other way |
| articulation point v, not the root | low[c] >= entry[v] for some child c | c's subtree cannot get past v |
| articulation point v, the root | two or more tree children | the children are connected only through the root |

For edges 0-1, 1-2, 2-0, 1-3, 3-4, from 0:

| Vertex | entry | low |
| --- | --- | --- |
| 0 | 0 | 0 |
| 1 | 1 | 0 |
| 2 | 2 | 0 |
| 3 | 3 | 3 |
| 4 | 4 | 4 |

Bridges: 1-3 because 3 > 1, and 3-4 because 4 > 3. Articulation points: 1 and 3. The triangle 0-1-2 has no bridge, because each edge has a way round.

## Operations and complexity

One DFS: O(V + E) time and O(V) extra space. Removing each edge in turn and testing connectivity would take O(E (V + E)).

## Implementation

```python
"""Bridges and articulation points of a simple undirected graph."""


def find_critical(neighbours):
    """Return (bridges, articulation points) as sets; a bridge is (parent, child)."""
    entry, low = {}, {}
    bridges, points = set(), set()

    def search(vertex, parent):
        """Number the subtree of vertex and record what is critical in it."""
        entry[vertex] = low[vertex] = len(entry)
        child_count = 0
        for neighbour in neighbours[vertex]:
            if neighbour == parent:
                continue
            if neighbour in entry:
                low[vertex] = min(low[vertex], entry[neighbour])
                continue
            child_count += 1
            search(neighbour, vertex)
            low[vertex] = min(low[vertex], low[neighbour])
            if low[neighbour] > entry[vertex]:
                bridges.add((vertex, neighbour))
            if parent is not None and low[neighbour] >= entry[vertex]:
                points.add(vertex)
        if parent is None and child_count > 1:
            points.add(vertex)

    for start in neighbours:
        if start not in entry:
            search(start, None)
    return bridges, points


graph = {0: [1, 2], 1: [0, 2, 3], 2: [0, 1], 3: [1, 4], 4: [3]}
assert find_critical(graph) == ({(1, 3), (3, 4)}, {1, 3})
two_triangles = {0: [1, 2, 3, 4], 1: [0, 2], 2: [0, 1], 3: [0, 4], 4: [0, 3]}
assert find_critical(two_triangles) == (set(), {0})  # a cut vertex without any bridge
```

It is recursive, so very long paths need a higher recursion limit or an explicit stack.

## Variants

- **2-edge-connected components**: remove all bridges, and the remaining pieces survive the loss of any one edge.
- **Biconnected components**: groups that survive the loss of any one vertex. Found with a stack of edges.
- **Bridge tree**: shrink each 2-edge-connected component to a vertex. The bridges then form a tree.

## When to use / signals in a problem

- "Critical connection", "single point of failure", reliability of networks.
- "Can every road be made one-way with everything still reachable?" Possible exactly when the graph is connected and has no bridges.

## Pitfalls

- Parallel edges: skipping the parent by vertex also skips a second edge to it. Skip by edge number instead.
- Using `>=` for bridges or `>` for articulation points.
- Forgetting the special rule for the root.
- Using `low[neighbour]` instead of `entry[neighbour]` for back edges, which gives wrong articulation points.

## Notes

The ends of a bridge are articulation points unless they have degree 1. An articulation point does not need to touch a bridge, as the two triangles sharing a vertex show.
