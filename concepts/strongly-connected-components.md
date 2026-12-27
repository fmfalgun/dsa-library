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

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>
#include <stdbool.h>
#include <string.h>

enum { VERTEX_COUNT = 5 };

typedef struct {
    bool edge[VERTEX_COUNT][VERTEX_COUNT];
    int order[VERTEX_COUNT], finished;  /* vertices by finishing time */
    int component[VERTEX_COUNT];        /* 0 while unknown */
} Graph;

/* First pass: appends the vertices reachable from vertex in finishing order. */
static void finish(Graph *graph, int vertex, bool visited[VERTEX_COUNT]) {
    visited[vertex] = true;
    for (int next = 0; next < VERTEX_COUNT; next++)
        if (graph->edge[vertex][next] && !visited[next]) finish(graph, next, visited);
    graph->order[graph->finished++] = vertex;
}

/* Second pass: labels everything that reaches vertex, following the edges backwards. */
static void label(Graph *graph, int vertex, int name) {
    graph->component[vertex] = name;
    for (int next = 0; next < VERTEX_COUNT; next++)
        if (graph->edge[next][vertex] && graph->component[next] == 0) label(graph, next, name);
}

/* Kosaraju's algorithm: fills component and returns the number of components. */
int strong_components(Graph *graph) {
    bool visited[VERTEX_COUNT] = {false};
    int components = 0;
    for (int vertex = 0; vertex < VERTEX_COUNT; vertex++)
        if (!visited[vertex]) finish(graph, vertex, visited);
    for (int place = VERTEX_COUNT - 1; place >= 0; place--)
        if (graph->component[graph->order[place]] == 0) label(graph, graph->order[place], ++components);
    return components;
}

int main(void) {
    Graph graph = {0};
    int edges[][2] = {{0, 1}, {1, 2}, {2, 0}, {2, 3}, {3, 4}, {4, 3}}, expected[] = {1, 1, 1, 2, 2};
    for (int index = 0; index < 6; index++) graph.edge[edges[index][0]][edges[index][1]] = true;
    assert(strong_components(&graph) == 2);
    for (int vertex = 0; vertex < VERTEX_COUNT; vertex++) assert(graph.component[vertex] == expected[vertex]);
    return 0;
}
```

### C++

```cpp
#include <algorithm>
#include <cassert>
#include <utility>
#include <vector>

/// Tarjan's algorithm: finds the strongly connected components in one pass.
class ComponentFinder {
public:
    explicit ComponentFinder(const std::vector<std::vector<int>>& graph)
        : graph_(graph), entered_(graph.size()), lowest_(graph.size()), closed_(graph.size()) {
        for (std::size_t vertex = 0; vertex < graph.size(); ++vertex)
            if (entered_[vertex] == 0) visit(static_cast<int>(vertex));
    }

    /// Returns the components; a component comes before those that lead to it.
    const std::vector<std::vector<int>>& components() const { return components_; }

private:
    /// Visits vertex; lowest_ becomes the earliest open vertex that it reaches.
    void visit(int vertex) {
        entered_[vertex] = lowest_[vertex] = ++clock_;
        open_.push_back(vertex);
        for (int next : graph_[vertex]) {
            if (entered_[next] == 0) visit(next);
            if (!closed_[next]) lowest_[vertex] = std::min(lowest_[vertex], lowest_[next]);
        }
        if (lowest_[vertex] != entered_[vertex]) return;
        std::vector<int> component;  // vertex is the first of its component
        do {
            component.push_back(open_.back());
            closed_[open_.back()] = true;
            open_.pop_back();
        } while (component.back() != vertex);
        components_.push_back(std::move(component));
    }

    const std::vector<std::vector<int>>& graph_;
    std::vector<int> entered_, lowest_, open_;
    std::vector<bool> closed_;
    std::vector<std::vector<int>> components_;
    int clock_ = 0;
};

int main() {
    const std::vector<std::vector<int>> graph{{1}, {2}, {0, 3}, {4}, {3}};
    const ComponentFinder finder(graph);
    assert((finder.components() == std::vector<std::vector<int>>{{4, 3}, {2, 1, 0}}));
}
```

### C# (.NET)

```csharp
using static Algorithms;

var components = StrongComponents([[1], [2], [0, 3], [4], [3]]);
Check(components.Count == 2);
Check(components[0].Order().SequenceEqual([0, 1, 2]) && components[1].Order().SequenceEqual([3, 4]));

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}

static class Algorithms
{
    // Kosaraju's algorithm: returns the strongly connected components.
    public static List<List<int>> StrongComponents(int[][] graph)
    {
        var reversed = graph.Select(_ => new List<int>()).ToArray();
        for (var start = 0; start < graph.Length; start++)
            foreach (var end in graph[start]) reversed[end].Add(start);
        var visited = new HashSet<int>();
        var finished = new List<int>();
        for (var vertex = 0; vertex < graph.Length; vertex++) Visit(graph, vertex, visited, finished);
        visited.Clear();
        var components = new List<List<int>>();
        foreach (var vertex in Enumerable.Reverse(finished))
        {
            var component = new List<int>();
            Visit(reversed, vertex, visited, component);
            if (component.Count > 0) components.Add(component);
        }
        return components;
    }

    // Adds the unvisited vertices reachable from vertex in finishing order.
    private static void Visit(IReadOnlyList<IEnumerable<int>> graph, int vertex, HashSet<int> visited, List<int> finished)
    {
        if (!visited.Add(vertex)) return;
        foreach (var next in graph[vertex]) Visit(graph, next, visited, finished);
        finished.Add(vertex);
    }
}
```

### Go

```go
package main

import "slices"

// visit appends the unvisited vertices reachable from vertex in finishing order.
func visit(graph [][]int, vertex int, visited []bool, finished []int) []int {
	if visited[vertex] {
		return finished
	}
	visited[vertex] = true
	for _, next := range graph[vertex] {
		finished = visit(graph, next, visited, finished)
	}
	return append(finished, vertex)
}

// strongComponents uses Kosaraju's algorithm.
func strongComponents(graph [][]int) [][]int {
	reversed := make([][]int, len(graph))
	visited, finished := make([]bool, len(graph)), []int{}
	for start, targets := range graph {
		for _, end := range targets {
			reversed[end] = append(reversed[end], start)
		}
		finished = visit(graph, start, visited, finished)
	}
	clear(visited)
	var components [][]int
	for _, vertex := range slices.Backward(finished) {
		if component := visit(reversed, vertex, visited, nil); component != nil {
			slices.Sort(component)
			components = append(components, component)
		}
	}
	return components
}

// check panics when a condition does not hold.
func check(condition bool) {
	if !condition {
		panic("check failed")
	}
}

func main() {
	components := strongComponents([][]int{{1}, {2}, {0, 3}, {4}, {3}})
	check(len(components) == 2)
	check(slices.Equal(components[0], []int{0, 1, 2}) && slices.Equal(components[1], []int{3, 4}))
}
```

### Java

```java
import java.util.*;

public class Main {
    /** Adds the unvisited vertices reachable from vertex in finishing order. */
    private static void visit(List<List<Integer>> graph, int vertex, Set<Integer> visited, List<Integer> finished) {
        if (!visited.add(vertex)) return;
        for (int next : graph.get(vertex)) visit(graph, next, visited, finished);
        finished.add(vertex);
    }

    /** Returns the graph with every edge turned around. */
    private static List<List<Integer>> reverse(List<List<Integer>> graph) {
        List<List<Integer>> reversed = new ArrayList<>();
        for (int vertex = 0; vertex < graph.size(); vertex++) reversed.add(new ArrayList<>());
        for (int start = 0; start < graph.size(); start++) {
            for (int end : graph.get(start)) reversed.get(end).add(start);
        }
        return reversed;
    }

    /** Kosaraju's algorithm: returns the strongly connected components. */
    static List<Set<Integer>> strongComponents(List<List<Integer>> graph) {
        Set<Integer> visited = new HashSet<>();
        List<Integer> finished = new ArrayList<>();
        for (int vertex = 0; vertex < graph.size(); vertex++) visit(graph, vertex, visited, finished);
        visited.clear();
        List<List<Integer>> reversed = reverse(graph);
        List<Set<Integer>> components = new ArrayList<>();
        for (int vertex : finished.reversed()) {
            List<Integer> component = new ArrayList<>();
            visit(reversed, vertex, visited, component);
            if (!component.isEmpty()) components.add(new HashSet<>(component));
        }
        return components;
    }

    /** Throws when a condition does not hold. */
    static void check(boolean condition) {
        if (!condition) throw new AssertionError("check failed");
    }

    public static void main(String[] args) {
        List<List<Integer>> graph = List.of(List.of(1), List.of(2), List.of(0, 3), List.of(4), List.of(3));
        check(strongComponents(graph).equals(List.of(Set.of(0, 1, 2), Set.of(3, 4))));
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';

/** Adds the unvisited vertices reachable from vertex in finishing order; returns the list. */
function visit(graph, vertex, visited, finished) {
  if (visited.has(vertex)) return finished;
  visited.add(vertex);
  for (const next of graph[vertex]) visit(graph, next, visited, finished);
  finished.push(vertex);
  return finished;
}

/** Kosaraju's algorithm: returns the strongly connected components. */
function strongComponents(graph) {
  const reversed = graph.map(() => []);
  graph.forEach((targets, start) => targets.forEach((end) => reversed[end].push(start)));
  const firstPass = new Set();
  const finished = [];
  for (const vertex of graph.keys()) visit(graph, vertex, firstPass, finished);
  const secondPass = new Set();
  return finished
    .toReversed()
    .map((vertex) => visit(reversed, vertex, secondPass, []))
    .filter((component) => component.length > 0);
}

const components = strongComponents([[1], [2], [0, 3], [4], [3]]);
assert.deepEqual(components.map((component) => component.toSorted()), [[0, 1, 2], [3, 4]]);
```

### Rust

```rust
/// Adds the unvisited vertices reachable from vertex in finishing order.
fn visit(graph: &[Vec<usize>], vertex: usize, visited: &mut [bool], finished: &mut Vec<usize>) {
    if std::mem::replace(&mut visited[vertex], true) {
        return;
    }
    for &next in &graph[vertex] {
        visit(graph, next, visited, finished);
    }
    finished.push(vertex);
}

/// Kosaraju's algorithm: returns the strongly connected components.
fn strong_components(graph: &[Vec<usize>]) -> Vec<Vec<usize>> {
    let mut reversed = vec![Vec::new(); graph.len()];
    let (mut visited, mut finished) = (vec![false; graph.len()], Vec::new());
    for (start, targets) in graph.iter().enumerate() {
        for &end in targets {
            reversed[end].push(start);
        }
        visit(graph, start, &mut visited, &mut finished);
    }
    visited.fill(false);
    let mut components = Vec::new();
    for &vertex in finished.iter().rev() {
        let mut component = Vec::new();
        visit(&reversed, vertex, &mut visited, &mut component);
        if !component.is_empty() {
            component.sort();
            components.push(component);
        }
    }
    components
}

fn main() {
    let components = strong_components(&[vec![1], vec![2], vec![0, 3], vec![4], vec![3]]);
    assert_eq!(components, [vec![0, 1, 2], vec![3, 4]]);
}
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
