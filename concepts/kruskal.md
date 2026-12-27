---
slug: kruskal
kind: concept
title: Kruskal's algorithm
summary: Builds a minimum spanning tree by taking edges from lightest to heaviest and skipping those that close a cycle.
type: algorithm
aliases: [kruskal minimum spanning tree, minimum spanning tree]
complexity:
  build: {time: "O(E log E)", space: "O(V + E)"}
prerequisites: [graph-representation, union-find, greedy]
tags: [graphs, greedy, union-find, sorting]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

You must connect all villages with cable at the lowest total cost. Build the cheapest link first, then the next cheapest, but skip any link between villages that are already connected.

A **spanning tree** connects all V vertices using exactly V - 1 edges. A **minimum spanning tree** (MST) has the smallest total weight.

## How it works

1. Sort the edges by weight.
2. For each edge in order, check whether its ends are already connected, using union-find.
3. If not, keep the edge and merge the two groups.
4. Stop after V - 1 edges.

For edges A-B 1, B-C 2, A-C 3, C-D 4, B-D 5:

| Edge | Decision | Total |
| --- | --- | --- |
| A-B 1 | keep | 1 |
| B-C 2 | keep | 3 |
| A-C 3 | skip, closes a cycle | 3 |
| C-D 4 | keep, now V - 1 = 3 edges | 7 |

**Why greedy works: the cut property.** Split the vertices into any two sides. The lightest edge that crosses is in some MST. Suppose an MST does not use it. Adding it creates a cycle, which must cross back over some other edge that is at least as heavy. Swapping the two keeps a spanning tree and does not raise the cost. When Kruskal keeps an edge, it is the lightest edge leaving one of the groups.

**The cycle property** is the opposite: the strictly heaviest edge of a cycle is in no MST.

## Operations and complexity

| Step | Time |
| --- | --- |
| sort the edges | O(E log E) = O(E log V) |
| E checks with union-find | O(E alpha(V)) |

Sorting dominates. If the edges are already sorted, it is almost linear.

| | Kruskal | Prim |
| --- | --- | --- |
| grows | many pieces that merge | one tree |
| needs | sorted edges, union-find | adjacency list, heap |
| good for | sparse graphs, edge lists | dense graphs |
| disconnected graph | gives a spanning forest | covers one component |

## Implementation

```python
"""Kruskal's minimum spanning tree."""


def find_root(parent, vertex):
    """Return the representative of vertex's group, shortening the path."""
    while parent[vertex] != vertex:
        parent[vertex] = parent[parent[vertex]]
        vertex = parent[vertex]
    return vertex


def kruskal(vertices, edges):
    """Return (total weight, chosen edges) of a minimum spanning tree.

    edges is a list of (start, end, weight). Raise ValueError if the graph is
    not connected.
    """
    parent = {vertex: vertex for vertex in vertices}
    chosen, total = [], 0
    for start, end, weight in sorted(edges, key=lambda edge: edge[2]):
        start_root, end_root = find_root(parent, start), find_root(parent, end)
        if start_root != end_root:
            parent[start_root] = end_root
            chosen.append((start, end, weight))
            total += weight
    if len(chosen) != len(parent) - 1:
        raise ValueError("the graph is not connected")
    return total, chosen


edges = [("A", "B", 1), ("A", "C", 3), ("B", "C", 2), ("B", "D", 5), ("C", "D", 4)]
assert kruskal("ABCD", edges) == (7, [("A", "B", 1), ("B", "C", 2), ("C", "D", 4)])
try:
    kruskal("ABCDE", edges)
    raise AssertionError("E is not connected")
except ValueError:
    pass
```

For brevity this uses path halving without union by size, which is O(log V) amortized per check. The full version is in union-find.

## Variants

- **Maximum spanning tree**: sort from heaviest to lightest.
- **Clustering**: stop when k groups are left. This gives k clusters that are as far apart as possible.
- **Boruvka**: every group picks its lightest outgoing edge in each round. Good for parallel work.
- **Second-best MST**: for each unused edge, swap it with the heaviest edge on the tree path between its ends.
- **Bottleneck path**: the MST path between two vertices minimises the largest edge used.

## When to use / signals in a problem

- "Connect everything at minimum cost": cables, roads, pipes.
- Edges are given as a list, or can be sorted cheaply.
- Some links already exist: merge those groups first, at no cost.

## Pitfalls

- Using an MST for shortest paths. They answer different questions.
- Checking for a cycle with a "visited" list instead of union-find. Two visited vertices can still be in different groups.
- Running it on a directed graph. That needs a different algorithm (Chu-Liu/Edmonds).
- Not checking that V - 1 edges were chosen.

## Notes

- If all weights are different, the MST is unique. With equal weights there may be several, but they all have the same sorted list of weights.
- The lightest edge of the graph is always in some MST.
- Adding a constant to every weight does not change which trees are minimum, because every spanning tree has V - 1 edges.
