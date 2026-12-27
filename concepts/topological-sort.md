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

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>
#include <stdbool.h>

enum { VERTEX_COUNT = 5 };

/* Writes a topological order and returns its length; less than VERTEX_COUNT means a cycle. */
int topological_order(bool edge[VERTEX_COUNT][VERTEX_COUNT], int order[VERTEX_COUNT]) {
    int in_degree[VERTEX_COUNT] = {0}, front = 0, rear = 0; /* order doubles as the queue */
    for (int start = 0; start < VERTEX_COUNT; start++)
        for (int end = 0; end < VERTEX_COUNT; end++) in_degree[end] += edge[start][end];
    for (int vertex = 0; vertex < VERTEX_COUNT; vertex++)
        if (in_degree[vertex] == 0) order[rear++] = vertex;
    while (front < rear) {
        int vertex = order[front++];
        for (int end = 0; end < VERTEX_COUNT; end++)
            if (edge[vertex][end] && --in_degree[end] == 0) order[rear++] = end;
    }
    return rear;
}

int main(void) {
    bool edge[VERTEX_COUNT][VERTEX_COUNT] = {0};
    edge[0][1] = edge[0][2] = edge[1][3] = edge[2][3] = edge[3][4] = true;
    int order[VERTEX_COUNT];
    assert(topological_order(edge, order) == 5);
    for (int place = 0; place < 5; place++) assert(order[place] == place);
    edge[4][1] = true;
    assert(topological_order(edge, order) == 2); /* only 0 and 2 are outside the cycle */
    return 0;
}
```

### C++

```cpp
#include <cassert>
#include <optional>
#include <vector>

/// Returns a topological order, or nothing if the graph has a cycle.
std::optional<std::vector<int>> topological_order(const std::vector<std::vector<int>>& graph) {
    std::vector<int> in_degree(graph.size()), order;
    for (const auto& targets : graph)
        for (int target : targets) ++in_degree[target];
    for (std::size_t vertex = 0; vertex < graph.size(); ++vertex)
        if (in_degree[vertex] == 0) order.push_back(static_cast<int>(vertex));
    for (std::size_t front = 0; front < order.size(); ++front)  // order doubles as the queue
        for (int target : graph[order[front]])
            if (--in_degree[target] == 0) order.push_back(target);
    if (order.size() < graph.size()) return std::nullopt;
    return order;
}

int main() {
    assert((topological_order({{1, 2}, {3}, {3}, {4}, {}}) == std::vector{0, 1, 2, 3, 4}));
    assert(!topological_order({{1}, {0}}));
}
```

### C# (.NET)

```csharp
using static Algorithms;

Check(TopologicalOrder([[1, 2], [3], [3], [4], []])!.SequenceEqual([0, 1, 2, 3, 4]));
Check(TopologicalOrder([[1], [0]]) == null);

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}

static class Algorithms
{
    // Returns a topological order, or null if the graph has a cycle.
    public static List<int>? TopologicalOrder(int[][] graph)
    {
        var inDegree = new int[graph.Length];
        foreach (var target in graph.SelectMany(targets => targets)) inDegree[target]++;
        var ready = new Queue<int>(Enumerable.Range(0, graph.Length).Where(vertex => inDegree[vertex] == 0));
        var order = new List<int>();
        while (ready.TryDequeue(out var vertex))
        {
            order.Add(vertex);
            foreach (var target in graph[vertex])
                if (--inDegree[target] == 0) ready.Enqueue(target);
        }
        return order.Count == graph.Length ? order : null;
    }
}
```

### Go

```go
package main

import "slices"

// topologicalOrder returns a topological order; ok is false if the graph has a cycle.
func topologicalOrder(graph [][]int) (order []int, ok bool) {
	inDegree := make([]int, len(graph))
	for _, targets := range graph {
		for _, target := range targets {
			inDegree[target]++
		}
	}
	for vertex, degree := range inDegree {
		if degree == 0 {
			order = append(order, vertex)
		}
	}
	for front := 0; front < len(order); front++ { // order doubles as the queue
		for _, target := range graph[order[front]] {
			if inDegree[target]--; inDegree[target] == 0 {
				order = append(order, target)
			}
		}
	}
	return order, len(order) == len(graph)
}

// check panics when a condition does not hold.
func check(condition bool) {
	if !condition {
		panic("check failed")
	}
}

func main() {
	order, ok := topologicalOrder([][]int{{1, 2}, {3}, {3}, {4}, {}})
	check(ok && slices.Equal(order, []int{0, 1, 2, 3, 4}))
	_, ok = topologicalOrder([][]int{{1}, {0}})
	check(!ok)
}
```

### Java

```java
import java.util.*;

public class Main {
    /** Returns a topological order; throws if the graph has a cycle. */
    static List<Integer> topologicalOrder(int[][] graph) {
        int[] inDegree = new int[graph.length];
        for (int[] targets : graph) {
            for (int target : targets) inDegree[target]++;
        }
        List<Integer> order = new ArrayList<>();
        for (int vertex = 0; vertex < graph.length; vertex++) {
            if (inDegree[vertex] == 0) order.add(vertex);
        }
        for (int front = 0; front < order.size(); front++) { // order doubles as the queue
            for (int target : graph[order.get(front)]) {
                if (--inDegree[target] == 0) order.add(target);
            }
        }
        if (order.size() < graph.length) throw new IllegalArgumentException("the graph has a cycle");
        return order;
    }

    /** Throws when a condition does not hold. */
    static void check(boolean condition) {
        if (!condition) throw new AssertionError("check failed");
    }

    public static void main(String[] args) {
        check(topologicalOrder(new int[][] {{1, 2}, {3}, {3}, {4}, {}}).equals(List.of(0, 1, 2, 3, 4)));
        boolean cycleFound = false;
        try {
            topologicalOrder(new int[][] {{1}, {0}});
        } catch (IllegalArgumentException expected) {
            cycleFound = true;
        }
        check(cycleFound);
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';

/** Returns a topological order, or null if the graph has a cycle. */
function topologicalOrder(graph) {
  const inDegree = new Array(graph.length).fill(0);
  for (const target of graph.flat()) inDegree[target] += 1;
  const order = [...graph.keys()].filter((vertex) => inDegree[vertex] === 0);
  for (const vertex of order) { // the loop also visits vertices added on the way
    for (const target of graph[vertex]) {
      inDegree[target] -= 1;
      if (inDegree[target] === 0) order.push(target);
    }
  }
  return order.length === graph.length ? order : null;
}

assert.deepEqual(topologicalOrder([[1, 2], [3], [3], [4], []]), [0, 1, 2, 3, 4]);
assert.equal(topologicalOrder([[1], [0]]), null);
```

### Rust

```rust
/// Returns a topological order, or None if the graph has a cycle.
fn topological_order(graph: &[Vec<usize>]) -> Option<Vec<usize>> {
    let mut in_degree = vec![0; graph.len()];
    for &target in graph.iter().flatten() {
        in_degree[target] += 1;
    }
    let mut order: Vec<usize> = (0..graph.len()).filter(|&vertex| in_degree[vertex] == 0).collect();
    let mut front = 0;
    while front < order.len() {
        for &target in &graph[order[front]] {
            in_degree[target] -= 1;
            if in_degree[target] == 0 {
                order.push(target);
            }
        }
        front += 1;
    }
    (order.len() == graph.len()).then_some(order)
}

fn main() {
    let graph = [vec![1, 2], vec![3], vec![3], vec![4], vec![]];
    assert_eq!(topological_order(&graph), Some(vec![0, 1, 2, 3, 4]));
    assert_eq!(topological_order(&[vec![1], vec![0]]), None);
}
```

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
