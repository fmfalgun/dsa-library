---
slug: strongly-connected-components
kind: concept
title: Strongly connected components
summary: Groups the vertices of a directed graph so that within each group every vertex can reach every other, in O(V + E).
type: algorithm
aliases: [scc, kosaraju's algorithm, tarjan's scc algorithm]
complexity:
  kosaraju: {time: "O(V + E)", space: "O(V + E)"}
  tarjan: {time: "O(V + E)", space: "O(V)"}
prerequisites: [depth-first-search, topological-sort]
tags: [graphs]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

In a city of one-way streets, a neighbourhood is a set of places where you can drive from any place to any other and back again. If you can leave a neighbourhood but not return, you have entered another one.

## How it works

Two vertices are in the same strongly connected component (SCC) when each can reach the other.

**The condensation.** Shrink every SCC to a single vertex. The result never has a cycle, because a cycle of components would merge into one component. So it is a DAG and has a topological order.

**Kosaraju's algorithm** uses two searches:

1. Run DFS on the graph and list vertices in order of finishing.
2. Reverse all edges.
3. Take vertices from last finished to first. Each DFS on the reversed graph collects exactly one SCC.

For edges 0->1, 1->2, 2->0, 2->3, 3->4, 4->3:

| Step | Result |
| --- | --- |
| finishing order | 4, 3, 2, 1, 0 |
| reversed edges | 1->0, 2->1, 0->2, 3->2, 4->3, 3->4 |
| search from 0 | {0, 2, 1} |
| search from 3 | {3, 4} |

**Why it works.** The vertex that finishes last lies in a component that no other component points into. Reversing the edges turns its outgoing edges into incoming ones, so the search cannot leave that component. Remove it and repeat the argument.

**Tarjan's algorithm** needs one DFS. It keeps a stack of open vertices, and for each vertex the lowest entry number it can reach among them. When that equals its own number, the vertex and everything above it on the stack form one SCC.

## Operations and complexity

| Algorithm | Time | Note |
| --- | --- | --- |
| Kosaraju | O(V + E) | two searches and a reversed copy; easy to remember |
| Tarjan | O(V + E) | one search and no reversed copy |
| a separate search from every vertex | O(V (V + E)) | too slow for large graphs |

Kosaraju gives the components in topological order of the condensation. Tarjan gives them in reverse topological order.

## Implementation

```python
"""Strongly connected components by Kosaraju's algorithm, without recursion."""


def finishing_order(neighbours):
    """Return all vertices in the order in which a depth-first search finishes them."""
    order, seen = [], set()
    for start in neighbours:
        if start in seen:
            continue
        seen.add(start)
        path = [(start, iter(neighbours[start]))]
        while path:
            vertex, remaining = path[-1]
            following = next((target for target in remaining if target not in seen), None)
            if following is None:
                order.append(vertex)
                path.pop()
            else:
                seen.add(following)
                path.append((following, iter(neighbours[following])))
    return order


def reverse_edges(neighbours):
    """Return a copy of the graph with every edge turned round."""
    reversed_graph = {vertex: [] for vertex in neighbours}
    for vertex, targets in neighbours.items():
        for target in targets:
            reversed_graph[target].append(vertex)
    return reversed_graph


def strong_components(neighbours):
    """Return the components as sets, in topological order of the condensation."""
    reversed_graph = reverse_edges(neighbours)
    components, assigned = [], set()
    for start in reversed(finishing_order(neighbours)):
        if start in assigned:
            continue
        component, waiting = {start}, [start]
        while waiting:
            for target in reversed_graph[waiting.pop()]:
                if target not in assigned and target not in component:
                    component.add(target)
                    waiting.append(target)
        assigned |= component
        components.append(component)
    return components


graph = {0: [1], 1: [2], 2: [0, 3], 3: [4], 4: [3]}
assert finishing_order(graph) == [4, 3, 2, 1, 0]
assert strong_components(graph) == [{0, 1, 2}, {3, 4}]
assert strong_components({0: [1], 1: []}) == [{0}, {1}]
```

## Variants

- **2-SAT**: each clause (a or b) becomes two edges, not a -> b and not b -> a. It can be satisfied exactly when no variable shares a component with its own negation.
- **DP on the condensation**: for example, the most coins collected on a walk that may revisit vertices.
- **Undirected version**: plain connected components. The related ideas there are bridges and articulation points.

## When to use / signals in a problem

- "Mutually reachable", circular dependencies, groups that follow each other.
- Simplifying a directed graph with cycles into a DAG.
- "Fewest edges to add so that everything is reachable": with s sources and t sinks in a condensation of more than one component, max(s, t) edges make the graph strongly connected.

## Pitfalls

- Using plain DFS components, which ignore the direction of edges.
- In step 3, following finishing order forwards instead of backwards.
- In Tarjan, using vertices that have already left the stack.
- Recursion depth on large graphs.

## Notes

Every vertex is in exactly one SCC, possibly alone. A directed graph is a DAG exactly when every SCC has one vertex and there are no self-loops.
