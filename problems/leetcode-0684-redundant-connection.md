---
slug: leetcode-0684-redundant-connection
kind: problem
title: "Redundant Connection"
summary: "Find the edge that closes the cycle in a tree with one extra edge."
source: leetcode
source_id: "684"
url: https://leetcode.com/problems/redundant-connection/
difficulty: Medium
uses: [union-find]
languages: [python]
tags: [graphs, union-find]
status: unsolved
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Problem in my own words

A tree with the vertices 1 to n received one extra edge. Given all edges in order, return the edge that can be removed so that a tree remains. If several qualify, return the last one in the input.

## Constraints

Up to about 1000 vertices, with as many edges as vertices. Check the judge page for the exact limits.

## Key observation

Add the edges one by one. An edge whose ends are already connected closes the cycle. All other edges of the cycle came earlier, so this is also the last possible one.

## Approaches

### Brute force

Before adding each edge, search for a path between its ends. O(n^2) time.

### Optimal: union-find

Merge the groups of both ends. The first edge inside one group is the answer. Almost O(n) time, O(n) space.

## Solution

```python
def redundant_edge(edges: list[list[int]]) -> list[int]:
    """Return the edge that closes the cycle."""
    parent = list(range(len(edges) + 1))

    def find(vertex: int) -> int:
        """Return the representative of vertex and shorten the path."""
        while parent[vertex] != vertex:
            parent[vertex] = parent[parent[vertex]]
            vertex = parent[vertex]
        return vertex

    for start, end in edges:
        start_group, end_group = find(start), find(end)
        if start_group == end_group:
            return [start, end]
        parent[start_group] = end_group
    raise ValueError("the edges contain no cycle")


assert redundant_edge([[1, 2], [1, 3], [2, 3]]) == [2, 3]
assert redundant_edge([[1, 2], [2, 3], [3, 4], [1, 4], [1, 5]]) == [1, 4]
```

## Edge cases and pitfalls

- The vertices start at 1, so there is one unused slot.
- Merge the representatives, not the vertices themselves.
- The input always contains exactly one cycle.

## What this problem teaches

`union-find` answers "are these two already connected?" while edges are being added. `kruskal` uses the same test.
