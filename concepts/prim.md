---
slug: prim
kind: concept
title: Prim's algorithm
summary: Grows a minimum spanning tree from one vertex by always adding the lightest edge that reaches a new vertex.
type: algorithm
aliases: [prim minimum spanning tree]
complexity:
  binary-heap: {time: "O(E log V)", space: "O(V + E)"}
  array: {time: "O(V^2)", space: "O(V)"}
  fibonacci-heap: {time: "O(E + V log V)", space: "O(V)"}
prerequisites: [graph-representation, heap, greedy]
related: [kruskal, dijkstra]
tags: [graphs, greedy, heaps]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

A town starts with one house connected to power. At each step, connect the house that is cheapest to reach from any house that already has power.

## How it works

1. Start with any vertex in the tree.
2. Among all edges from the tree to a vertex outside it, take the lightest.
3. Add that vertex, and consider its edges too.
4. Repeat until all vertices are in.

For edges A-B 1, B-C 2, A-C 3, C-D 4, B-D 5, starting at A:

| Added | Edge | Total | Edges now waiting |
| --- | --- | --- | --- |
| A | none | 0 | A-B 1, A-C 3 |
| B | A-B 1 | 1 | B-C 2, A-C 3, B-D 5 |
| C | B-C 2 | 3 | A-C 3 (outdated), C-D 4, B-D 5 |
| D | C-D 4 | 7 | done |

**Why it is correct.** The vertices in the tree and those outside form a cut. By the cut property (explained in kruskal), the lightest edge across it is always safe to add.

**Difference from Dijkstra.** The code is almost the same, but the priority is not. Prim uses the weight of the single edge. Dijkstra uses the whole distance from the source.

## Operations and complexity

| Priority queue | Time | Best for |
| --- | --- | --- |
| plain array | O(V^2) | dense graphs, adjacency matrix |
| binary heap | O(E log V) | sparse graphs |
| Fibonacci heap | O(E + V log V) | theory |

For a dense graph with E close to V^2, the array version's O(V^2) beats the heap's O(V^2 log V).

## Implementation

```python
"""Prim's minimum spanning tree with a binary heap."""

import heapq


def prim(neighbours, start):
    """Return (total weight, chosen edges) of a minimum spanning tree.

    neighbours maps each vertex to a list of (neighbour, weight), with every
    edge stored in both directions. Raise ValueError if the graph is not connected.
    """
    in_tree = {start}
    chosen, total = [], 0
    waiting = [(weight, start, neighbour) for neighbour, weight in neighbours[start]]
    heapq.heapify(waiting)
    while waiting and len(in_tree) < len(neighbours):
        weight, inside, added = heapq.heappop(waiting)
        if added in in_tree:
            continue  # an outdated entry
        in_tree.add(added)
        chosen.append((inside, added, weight))
        total += weight
        for neighbour, next_weight in neighbours[added]:
            if neighbour not in in_tree:
                heapq.heappush(waiting, (next_weight, added, neighbour))
    if len(in_tree) != len(neighbours):
        raise ValueError("the graph is not connected")
    return total, chosen


graph = {
    "A": [("B", 1), ("C", 3)],
    "B": [("A", 1), ("C", 2), ("D", 5)],
    "C": [("A", 3), ("B", 2), ("D", 4)],
    "D": [("B", 5), ("C", 4)],
}
assert prim(graph, "A") == (7, [("A", "B", 1), ("B", "C", 2), ("C", "D", 4)])
assert prim(graph, "D")[0] == 7  # the total does not depend on the start
```

This is the lazy version, whose heap can hold O(E) edges. The eager version keeps one entry per vertex outside the tree and lowers its key.

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>
#include <limits.h>
#include <stdbool.h>

enum { VERTEX_COUNT = 4 }; /* weight 0 means no edge */

/* Returns the weight of a minimum spanning tree in O(V^2), or -1 if not connected. */
int prim(int weight[VERTEX_COUNT][VERTEX_COUNT]) {
    int cheapest[VERTEX_COUNT], total = 0; /* lightest edge from the tree to each vertex */
    bool in_tree[VERTEX_COUNT] = {false};
    for (int vertex = 0; vertex < VERTEX_COUNT; vertex++) cheapest[vertex] = INT_MAX;
    cheapest[0] = 0;
    for (int added = 0; added < VERTEX_COUNT; added++) {
        int next = -1;
        for (int vertex = 0; vertex < VERTEX_COUNT; vertex++)
            if (!in_tree[vertex] && (next < 0 || cheapest[vertex] < cheapest[next])) next = vertex;
        if (cheapest[next] == INT_MAX) return -1;
        in_tree[next] = true;
        total += cheapest[next];
        for (int end = 0; end < VERTEX_COUNT; end++)
            if (weight[next][end] != 0 && weight[next][end] < cheapest[end]) cheapest[end] = weight[next][end];
    }
    return total;
}

int main(void) {
    int weight[VERTEX_COUNT][VERTEX_COUNT] = {{0, 1, 3, 0}, {1, 0, 2, 5}, {3, 2, 0, 4}, {0, 5, 4, 0}};
    assert(prim(weight) == 7);
    int separate[VERTEX_COUNT][VERTEX_COUNT] = {{0, 1, 0, 0}, {1, 0, 0, 0}};
    assert(prim(separate) == -1);
    return 0;
}
```

### C++

```cpp
#include <cassert>
#include <functional>
#include <optional>
#include <queue>
#include <utility>
#include <vector>

struct Edge {
    int end, weight;
};

/// Returns the weight of a minimum spanning tree, or nothing if not connected.
std::optional<int> prim(const std::vector<std::vector<Edge>>& graph) {
    std::vector<bool> in_tree(graph.size());
    using Entry = std::pair<int, int>;  // weight, vertex
    std::priority_queue<Entry, std::vector<Entry>, std::greater<>> waiting;
    waiting.push({0, 0});
    std::size_t added = 0;
    int total = 0;
    while (!waiting.empty()) {
        auto [weight, vertex] = waiting.top();
        waiting.pop();
        if (in_tree[vertex]) continue;  // an outdated entry
        in_tree[vertex] = true;
        ++added;
        total += weight;
        for (const Edge& edge : graph[vertex])
            if (!in_tree[edge.end]) waiting.push({edge.weight, edge.end});
    }
    if (added < graph.size()) return std::nullopt;
    return total;
}

int main() {
    assert(prim({{{1, 1}, {2, 3}}, {{0, 1}, {2, 2}, {3, 5}}, {{0, 3}, {1, 2}, {3, 4}}, {{1, 5}, {2, 4}}}) == 7);
    assert(!prim({{}, {}}));
}
```

### C# (.NET)

```csharp
using static Algorithms;

Check(Prim([[(1, 1), (2, 3)], [(0, 1), (2, 2), (3, 5)], [(0, 3), (1, 2), (3, 4)], [(1, 5), (2, 4)]]) == 7);
Check(Prim([[], []]) == null);

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}

static class Algorithms
{
    // Returns the weight of a minimum spanning tree, or null if not connected.
    public static int? Prim((int End, int Weight)[][] graph)
    {
        var inTree = new HashSet<int>();
        var waiting = new PriorityQueue<int, int>([(0, 0)]);
        var total = 0;
        while (waiting.TryDequeue(out var vertex, out var weight))
        {
            if (!inTree.Add(vertex)) continue; // an outdated entry
            total += weight;
            foreach (var edge in graph[vertex])
                if (!inTree.Contains(edge.End)) waiting.Enqueue(edge.End, edge.Weight);
        }
        return inTree.Count == graph.Length ? total : null;
    }
}
```

### Go

```go
package main

import (
	"math"
	"slices"
)

const noEdge = math.MaxInt

// prim returns the weight of a minimum spanning tree in O(V^2); ok is false if not connected.
func prim(weight [][]int) (total int, ok bool) {
	cheapest := slices.Clone(weight[0]) // lightest edge from the tree to each vertex
	inTree := make([]bool, len(weight))
	inTree[0] = true
	for range len(weight) - 1 {
		next := -1
		for vertex, cost := range cheapest {
			if !inTree[vertex] && (next < 0 || cost < cheapest[next]) {
				next = vertex
			}
		}
		if cheapest[next] == noEdge {
			return 0, false
		}
		inTree[next] = true
		total += cheapest[next]
		for vertex, cost := range weight[next] {
			cheapest[vertex] = min(cheapest[vertex], cost)
		}
	}
	return total, true
}

// check panics when a condition does not hold.
func check(condition bool) {
	if !condition {
		panic("check failed")
	}
}

func main() {
	total, ok := prim([][]int{{noEdge, 1, 3, noEdge}, {1, noEdge, 2, 5}, {3, 2, noEdge, 4}, {noEdge, 5, 4, noEdge}})
	check(ok && total == 7)
	_, ok = prim([][]int{{noEdge, noEdge}, {noEdge, noEdge}})
	check(!ok)
}
```

### Java

```java
import java.util.*;

public class Main {
    record Edge(int end, int weight) {}

    /** Returns the weight of a minimum spanning tree; throws if not connected. */
    static int prim(List<List<Edge>> graph) {
        Set<Integer> inTree = new HashSet<>();
        PriorityQueue<Edge> waiting = new PriorityQueue<>(Comparator.comparingInt(Edge::weight));
        waiting.add(new Edge(0, 0));
        int total = 0;
        while (!waiting.isEmpty()) {
            Edge lightest = waiting.remove();
            if (!inTree.add(lightest.end())) continue; // an outdated entry
            total += lightest.weight();
            waiting.addAll(graph.get(lightest.end()));
        }
        if (inTree.size() < graph.size()) throw new IllegalArgumentException("not connected");
        return total;
    }

    /** Throws when a condition does not hold. */
    static void check(boolean condition) {
        if (!condition) throw new AssertionError("check failed");
    }

    public static void main(String[] args) {
        List<List<Edge>> graph = List.of(
                List.of(new Edge(1, 1), new Edge(2, 3)), List.of(new Edge(0, 1), new Edge(2, 2), new Edge(3, 5)),
                List.of(new Edge(0, 3), new Edge(1, 2), new Edge(3, 4)), List.of(new Edge(1, 5), new Edge(2, 4)));
        check(prim(graph) == 7);
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';

/** Returns the weight of a minimum spanning tree in O(V^2), or null if not connected. */
function prim(weights) {
  const cheapest = [...weights[0]]; // lightest edge from the tree to each vertex
  const outside = new Set([...weights.keys()].slice(1));
  let total = 0;
  while (outside.size > 0) {
    const next = [...outside].reduce((best, vertex) => (cheapest[vertex] < cheapest[best] ? vertex : best));
    if (cheapest[next] === Infinity) return null;
    outside.delete(next);
    total += cheapest[next];
    for (const vertex of outside) cheapest[vertex] = Math.min(cheapest[vertex], weights[next][vertex]);
  }
  return total;
}

const none = Infinity;
assert.equal(prim([[none, 1, 3, none], [1, none, 2, 5], [3, 2, none, 4], [none, 5, 4, none]]), 7);
assert.equal(prim([[none, none], [none, none]]), null);
```

### Rust

```rust
use std::cmp::Reverse;
use std::collections::{BinaryHeap, HashSet};

/// Returns the weight of a minimum spanning tree, or None if not connected.
/// graph[v] lists (end, weight), with each edge stored in both directions.
fn prim(graph: &[Vec<(usize, u32)>]) -> Option<u32> {
    let mut in_tree = HashSet::new();
    let mut waiting = BinaryHeap::from([Reverse((0, 0))]); // weight, vertex
    let mut total = 0;
    while let Some(Reverse((weight, vertex))) = waiting.pop() {
        if !in_tree.insert(vertex) {
            continue; // an outdated entry
        }
        total += weight;
        waiting.extend(graph[vertex].iter().map(|&(end, weight)| Reverse((weight, end))));
    }
    (in_tree.len() == graph.len()).then_some(total)
}

fn main() {
    let graph = [
        vec![(1, 1), (2, 3)],
        vec![(0, 1), (2, 2), (3, 5)],
        vec![(0, 3), (1, 2), (3, 4)],
        vec![(1, 5), (2, 4)],
    ];
    assert_eq!(prim(&graph), Some(7));
    assert_eq!(prim(&[vec![], vec![]]), None);
}
```

## Variants

- **Array version**: keep the cheapest link for each outside vertex and scan for the minimum. Simple, and best for complete graphs, such as points in a plane.
- **Eager version**: an indexed heap with decrease-key.
- **Spanning forest**: restart from each vertex that is not yet covered.

## When to use / signals in a problem

- Minimum cost to connect everything, with a dense graph or an adjacency structure.
- Points where every pair can be connected: compute weights when needed and use the O(V^2) array version.
- For a sparse edge list, Kruskal is usually simpler.

## Pitfalls

- Adding the total distance to the priority. That turns it into Dijkstra and gives a shortest path tree.
- Counting the weight of an outdated entry before checking whether the vertex is already in the tree.
- Storing undirected edges in one direction only.
- Assuming the graph is connected.

## Notes

Exams may ask which edge order is possible for Prim and which for Kruskal. In Prim, every chosen edge must touch the current tree. In Kruskal, weights never decrease, but the chosen edges may be in separate pieces.
