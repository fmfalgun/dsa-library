---
slug: graph-representation
kind: concept
title: Graphs and their representation
summary: Vertices joined by edges, stored as an adjacency list, adjacency matrix or edge list depending on density and use.
type: data-structure
aliases: [graph, adjacency list, adjacency matrix, edge list]
complexity:
  build-adjacency-list: {time: "O(V + E)", space: "O(V + E)"}
  build-adjacency-matrix: {time: "O(V^2)", space: "O(V^2)"}
  edge-lookup-list: {time: "O(degree)", space: "O(1)"}
  edge-lookup-matrix: {time: "O(1)", space: "O(1)"}
prerequisites: [arrays, linked-list, hash-table]
related: [binary-tree]
tags: [graphs]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

A graph is a map of connections: cities and roads, people and friendships, web pages and links. The places are vertices and the connections are edges. A tree is a special graph that is connected and has no cycles.

## How it works

| Term | Meaning |
| --- | --- |
| directed / undirected | edges have a direction, or work both ways |
| weighted | each edge has a cost |
| degree | edges at a vertex; directed graphs have in-degree and out-degree |
| path | a sequence of vertices joined by edges |
| cycle | a path that returns to its start without reusing an edge |
| connected | undirected: every pair of vertices has a path |
| strongly connected | directed: every pair has a path both ways |
| DAG | directed acyclic graph |
| bipartite | vertices split into two groups with edges only between the groups |
| dense / sparse | E close to V^2, or E close to V |

**Three ways to store it.** For the undirected graph with edges 0-1, 0-2, 1-2, 2-3:

```text
Adjacency list        Adjacency matrix        Edge list
0: 1, 2                   0 1 2 3             (0, 1)
1: 0, 2               0   0 1 1 0             (0, 2)
2: 0, 1, 3            1   1 0 1 0             (1, 2)
3: 2                  2   1 1 0 1             (2, 3)
                      3   0 0 1 0
```

In an undirected graph each edge appears twice in the list, and the matrix is symmetric.

## Operations and complexity

| Operation | Adjacency list | Adjacency matrix | Edge list |
| --- | --- | --- | --- |
| space | O(V + E) | O(V^2) | O(E) |
| is u joined to v? | O(degree of u) | O(1) | O(E) |
| all neighbours of u | O(degree of u) | O(V) | O(E) |
| add an edge | O(1) | O(1) | O(1) |
| remove an edge | O(degree) | O(1) | O(E) |
| full BFS or DFS | O(V + E) | O(V^2) | poor fit |

**Useful facts**

- Undirected: the degrees sum to 2E, so the number of odd-degree vertices is even.
- Directed: in-degrees and out-degrees each sum to E.
- A simple undirected graph has at most V(V - 1)/2 edges, and a directed one V(V - 1).
- There are 2^(V(V - 1)/2) simple undirected graphs on V labelled vertices.
- A tree has exactly V - 1 edges. An undirected graph with V or more edges must have a cycle.
- A graph is bipartite exactly when it has no odd-length cycle.
- Entry (i, j) of the k-th power of the adjacency matrix counts walks of length k from i to j.

## Implementation

```python
"""Weighted graph as an adjacency list, with conversion to a matrix."""


class Graph:
    """Graph on vertices 0 .. vertex_count - 1."""

    def __init__(self, vertex_count, directed=False):
        """Create the vertices with no edges."""
        self.directed = directed
        self.neighbours = [[] for _ in range(vertex_count)]

    def add_edge(self, start, end, weight=1):
        """Add an edge; undirected graphs store it in both directions."""
        self.neighbours[start].append((end, weight))
        if not self.directed:
            self.neighbours[end].append((start, weight))

    def has_edge(self, start, end):
        """Return whether an edge leads from start to end."""
        return any(vertex == end for vertex, _ in self.neighbours[start])

    def to_matrix(self):
        """Return the matrix of weights, with None where there is no edge."""
        count = len(self.neighbours)
        matrix = [[None] * count for _ in range(count)]
        for start, edges in enumerate(self.neighbours):
            for end, weight in edges:
                matrix[start][end] = weight
        return matrix


graph = Graph(4)
for start, end in [(0, 1), (0, 2), (1, 2), (2, 3)]:
    graph.add_edge(start, end)
assert graph.has_edge(3, 2) and not graph.has_edge(0, 3)
assert sum(len(edges) for edges in graph.neighbours) == 2 * 4  # degrees sum to 2E
assert graph.to_matrix()[2] == [1, 1, None, 1]

one_way = Graph(2, directed=True)
one_way.add_edge(0, 1, weight=5)
assert one_way.has_edge(0, 1) and not one_way.has_edge(1, 0)
```

When vertices are names instead of numbers, use a dictionary of lists: `collections.defaultdict(list)`.

## Variants

- **Implicit graph**: neighbours are computed, not stored. Grid cells and puzzle states are the usual examples.
- **Multigraph**: allows several edges between the same pair.
- **Adjacency set**: a hash set per vertex gives expected O(1) edge lookup.
- **Compressed sparse row**: all neighbours in one array plus a start index per vertex. Compact and fast for fixed graphs.

## When to use / signals in a problem

| Situation | Choose |
| --- | --- |
| sparse graph, most problems | adjacency list |
| dense graph, or many "is there an edge?" checks | adjacency matrix |
| algorithms that process edges in weight order, such as Kruskal | edge list |
| a grid | implicit graph |

Words such as "network", "dependencies", "connected", "reachable" and "fewest steps" often hide a graph.

## Pitfalls

- Adding only one direction for an undirected edge.
- `[[0] * n] * n` in Python repeats the same row object n times. Use a comprehension.
- Using 0 to mean "no edge" when a weight of 0 is allowed.
- Allocating a matrix for V = 10^5, which needs 10^10 cells.
- Assuming the graph is connected. Loop over all vertices as starting points.
- Vertices numbered from 1 in the input but from 0 in the code.

## Notes

A graph algorithm described as O(V + E) assumes an adjacency list. With a matrix the same algorithm is O(V^2), because finding the neighbours of each vertex takes O(V).
