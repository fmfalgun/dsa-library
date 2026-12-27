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

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>
#include <stdlib.h>

enum { MAX_VERTICES = 100 };

typedef struct {
    int start, end, weight;
} Edge;

/* Orders edges by weight for qsort. */
static int by_weight(const void *first, const void *second) {
    int left = ((const Edge *)first)->weight, right = ((const Edge *)second)->weight;
    return (left > right) - (left < right);
}

/* Returns the representative of vertex's group, shortening the path. */
static int find(int *parent, int vertex) {
    while (parent[vertex] != vertex) vertex = parent[vertex] = parent[parent[vertex]];
    return vertex;
}

/* Returns the weight of a minimum spanning tree, or -1 if not connected. Sorts edges. */
int kruskal(int vertex_count, Edge *edges, size_t edge_count) {
    int parent[MAX_VERTICES], total = 0, missing = vertex_count - 1;
    for (int vertex = 0; vertex < vertex_count; vertex++) parent[vertex] = vertex;
    qsort(edges, edge_count, sizeof *edges, by_weight);
    for (size_t index = 0; index < edge_count; index++) {
        int start = find(parent, edges[index].start), end = find(parent, edges[index].end);
        if (start == end) continue; /* the edge would close a cycle */
        parent[start] = end;
        total += edges[index].weight;
        missing--;
    }
    return missing == 0 ? total : -1;
}

int main(void) {
    Edge edges[] = {{0, 2, 3}, {0, 1, 1}, {1, 3, 5}, {1, 2, 2}, {2, 3, 4}};
    assert(kruskal(4, edges, 5) == 7);
    assert(kruskal(5, edges, 5) == -1);
    return 0;
}
```

### C++

```cpp
#include <algorithm>
#include <cassert>
#include <numeric>
#include <vector>

struct Edge {
    int start, end, weight;
};

/// Returns the edges of a minimum spanning tree (a forest if not connected).
std::vector<Edge> kruskal(int vertex_count, std::vector<Edge> edges) {
    std::vector<int> parent(vertex_count);
    std::iota(parent.begin(), parent.end(), 0);
    auto find = [&parent](int vertex) {
        while (parent[vertex] != vertex) vertex = parent[vertex] = parent[parent[vertex]];
        return vertex;
    };
    std::ranges::sort(edges, {}, &Edge::weight);
    std::vector<Edge> chosen;
    for (const Edge& edge : edges) {
        int start = find(edge.start), end = find(edge.end);
        if (start == end) continue;  // the edge would close a cycle
        parent[start] = end;
        chosen.push_back(edge);
    }
    return chosen;
}

int main() {
    auto tree = kruskal(4, {{0, 2, 3}, {0, 1, 1}, {1, 3, 5}, {1, 2, 2}, {2, 3, 4}});
    int total = 0;
    for (const Edge& edge : tree) total += edge.weight;
    assert(tree.size() == 3 && total == 7);
}
```

### C# (.NET)

```csharp
using static Algorithms;

var tree = Kruskal(4, [(0, 2, 3), (0, 1, 1), (1, 3, 5), (1, 2, 2), (2, 3, 4)]);
Check(tree.SequenceEqual([(0, 1, 1), (1, 2, 2), (2, 3, 4)]));

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}

static class Algorithms
{
    // Returns the edges of a minimum spanning tree (a forest if not connected).
    public static List<(int Start, int End, int Weight)> Kruskal(int vertexCount, IEnumerable<(int Start, int End, int Weight)> edges)
    {
        var parent = Enumerable.Range(0, vertexCount).ToArray();

        // Returns the representative of vertex's group, shortening the path.
        int Find(int vertex)
        {
            while (parent[vertex] != vertex) vertex = parent[vertex] = parent[parent[vertex]];
            return vertex;
        }

        var chosen = new List<(int, int, int)>();
        foreach (var edge in edges.OrderBy(edge => edge.Weight))
        {
            int start = Find(edge.Start), end = Find(edge.End);
            if (start == end) continue; // the edge would close a cycle
            parent[start] = end;
            chosen.Add(edge);
        }
        return chosen;
    }
}
```

### Go

```go
package main

import (
	"cmp"
	"slices"
)

type edge struct{ start, end, weight int }

// kruskal returns the edges of a minimum spanning tree (a forest if not connected).
func kruskal(vertexCount int, edges []edge) []edge {
	parent := make([]int, vertexCount)
	for vertex := range parent {
		parent[vertex] = vertex
	}
	find := func(vertex int) int {
		for parent[vertex] != vertex {
			parent[vertex] = parent[parent[vertex]]
			vertex = parent[vertex]
		}
		return vertex
	}
	byWeight := func(first, second edge) int { return cmp.Compare(first.weight, second.weight) }
	var chosen []edge
	for _, e := range slices.SortedFunc(slices.Values(edges), byWeight) {
		start, end := find(e.start), find(e.end)
		if start != end { // otherwise the edge would close a cycle
			parent[start] = end
			chosen = append(chosen, e)
		}
	}
	return chosen
}

// check panics when a condition does not hold.
func check(condition bool) {
	if !condition {
		panic("check failed")
	}
}

func main() {
	tree := kruskal(4, []edge{{0, 2, 3}, {0, 1, 1}, {1, 3, 5}, {1, 2, 2}, {2, 3, 4}})
	check(slices.Equal(tree, []edge{{0, 1, 1}, {1, 2, 2}, {2, 3, 4}}))
}
```

### Java

```java
import java.util.*;

public class Main {
    record Edge(int start, int end, int weight) {}

    /** Returns the representative of vertex's group, shortening the path. */
    private static int find(int[] parent, int vertex) {
        while (parent[vertex] != vertex) {
            parent[vertex] = parent[parent[vertex]];
            vertex = parent[vertex];
        }
        return vertex;
    }

    /** Returns the edges of a minimum spanning tree (a forest if not connected). */
    static List<Edge> kruskal(int vertexCount, List<Edge> edges) {
        int[] parent = new int[vertexCount];
        Arrays.setAll(parent, vertex -> vertex);
        List<Edge> sorted = new ArrayList<>(edges);
        sorted.sort(Comparator.comparingInt(Edge::weight));
        List<Edge> chosen = new ArrayList<>();
        for (Edge edge : sorted) {
            int start = find(parent, edge.start());
            int end = find(parent, edge.end());
            if (start == end) continue; // the edge would close a cycle
            parent[start] = end;
            chosen.add(edge);
        }
        return chosen;
    }

    /** Throws when a condition does not hold. */
    static void check(boolean condition) {
        if (!condition) throw new AssertionError("check failed");
    }

    public static void main(String[] args) {
        List<Edge> tree = kruskal(4, List.of(new Edge(0, 2, 3), new Edge(0, 1, 1), new Edge(1, 3, 5),
                new Edge(1, 2, 2), new Edge(2, 3, 4)));
        check(tree.equals(List.of(new Edge(0, 1, 1), new Edge(1, 2, 2), new Edge(2, 3, 4))));
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';

/** Returns the edges [start, end, weight] of a minimum spanning tree (a forest if not connected). */
function kruskal(vertexCount, edges) {
  const parent = Array.from({ length: vertexCount }, (_, vertex) => vertex);
  const find = (vertex) => {
    while (parent[vertex] !== vertex) {
      parent[vertex] = parent[parent[vertex]];
      vertex = parent[vertex];
    }
    return vertex;
  };
  const byWeight = edges.toSorted((first, second) => first[2] - second[2]);
  return byWeight.filter(([start, end]) => {
    const [startRoot, endRoot] = [find(start), find(end)];
    parent[startRoot] = endRoot;
    return startRoot !== endRoot; // equal roots: the edge would close a cycle
  });
}

const tree = kruskal(4, [[0, 2, 3], [0, 1, 1], [1, 3, 5], [1, 2, 2], [2, 3, 4]]);
assert.deepEqual(tree, [[0, 1, 1], [1, 2, 2], [2, 3, 4]]);
```

### Rust

```rust
type Edge = (usize, usize, i32); // start, end, weight

/// Returns the representative of vertex's group, shortening the path.
fn find(parent: &mut [usize], mut vertex: usize) -> usize {
    while parent[vertex] != vertex {
        parent[vertex] = parent[parent[vertex]];
        vertex = parent[vertex];
    }
    vertex
}

/// Returns the edges of a minimum spanning tree (a forest if not connected).
fn kruskal(vertex_count: usize, mut edges: Vec<Edge>) -> Vec<Edge> {
    let mut parent: Vec<usize> = (0..vertex_count).collect();
    edges.sort_by_key(|edge| edge.2);
    edges.retain(|&(start, end, _)| {
        let (start, end) = (find(&mut parent, start), find(&mut parent, end));
        parent[start] = end;
        start != end // equal roots: the edge would close a cycle
    });
    edges
}

fn main() {
    let tree = kruskal(4, vec![(0, 2, 3), (0, 1, 1), (1, 3, 5), (1, 2, 2), (2, 3, 4)]);
    assert_eq!(tree, [(0, 1, 1), (1, 2, 2), (2, 3, 4)]);
}
```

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
