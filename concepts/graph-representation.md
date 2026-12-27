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

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>
#include <stdbool.h>
#include <stdlib.h>

enum { VERTEX_COUNT = 4 };

typedef struct Edge {
    int end;
    struct Edge *next;
} Edge;

typedef struct {
    Edge *neighbours[VERTEX_COUNT];
} Graph;

/* Adds one directed edge. Aborts when out of memory. */
void add_arc(Graph *graph, int start, int end) {
    Edge *edge = malloc(sizeof *edge);
    if (edge == NULL) abort();
    *edge = (Edge){end, graph->neighbours[start]};
    graph->neighbours[start] = edge;
}

/* Returns whether an edge leads from start to end. */
bool has_edge(const Graph *graph, int start, int end) {
    const Edge *edge = graph->neighbours[start];
    while (edge != NULL && edge->end != end) edge = edge->next;
    return edge != NULL;
}

/* Frees all edges. */
void free_graph(Graph *graph) {
    for (int vertex = 0; vertex < VERTEX_COUNT; vertex++) {
        while (graph->neighbours[vertex] != NULL) {
            Edge *removed = graph->neighbours[vertex];
            graph->neighbours[vertex] = removed->next;
            free(removed);
        }
    }
}

int main(void) {
    int edges[][2] = {{0, 1}, {0, 2}, {1, 2}, {2, 3}};
    Graph graph = {0};
    for (int index = 0; index < 4; index++) { /* undirected: store both directions */
        add_arc(&graph, edges[index][0], edges[index][1]);
        add_arc(&graph, edges[index][1], edges[index][0]);
    }
    assert(has_edge(&graph, 3, 2) && !has_edge(&graph, 0, 3));
    free_graph(&graph);
    return 0;
}
```

### C++

```cpp
#include <cassert>
#include <vector>

struct Edge {
    int end, weight;
};

/// Undirected weighted graph as an adjacency list.
class Graph {
public:
    explicit Graph(int vertex_count) : neighbours_(vertex_count) {}

    /// Adds an edge in both directions.
    void add_edge(int start, int end, int weight = 1) {
        neighbours_[start].push_back({end, weight});
        neighbours_[end].push_back({start, weight});
    }

    const std::vector<Edge>& neighbours(int vertex) const { return neighbours_[vertex]; }

    /// Returns the matrix of weights, with 0 where there is no edge.
    std::vector<std::vector<int>> to_matrix() const {
        std::vector matrix(neighbours_.size(), std::vector<int>(neighbours_.size()));
        for (std::size_t start = 0; start < neighbours_.size(); ++start)
            for (auto [end, weight] : neighbours_[start]) matrix[start][end] = weight;
        return matrix;
    }

private:
    std::vector<std::vector<Edge>> neighbours_;
};

int main() {
    Graph graph(4);
    graph.add_edge(0, 1);
    graph.add_edge(0, 2);
    graph.add_edge(1, 2);
    graph.add_edge(2, 3, 5);
    assert(graph.neighbours(2).size() == 3);
    assert((graph.to_matrix()[2] == std::vector{1, 1, 0, 5}));
}
```

### C# (.NET)

```csharp
using static Algorithms;

var graph = ToAdjacencyList(4, [(0, 1), (0, 2), (1, 2), (2, 3)]);
Check(graph[2].SequenceEqual([0, 1, 3]) && graph.Sum(list => list.Count) == 2 * 4);
Check(ToMatrix(graph)[3, 2] && !ToMatrix(graph)[0, 3]);

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}

static class Algorithms
{
    // Returns the adjacency list of an undirected graph.
    public static List<int>[] ToAdjacencyList(int vertexCount, IEnumerable<(int Start, int End)> edges)
    {
        var neighbours = new List<int>[vertexCount];
        for (var vertex = 0; vertex < vertexCount; vertex++) neighbours[vertex] = [];
        foreach (var (start, end) in edges)
        {
            neighbours[start].Add(end);
            neighbours[end].Add(start);
        }
        return neighbours;
    }

    // Returns a matrix that is true where an edge exists.
    public static bool[,] ToMatrix(List<int>[] neighbours)
    {
        var matrix = new bool[neighbours.Length, neighbours.Length];
        for (var start = 0; start < neighbours.Length; start++)
            foreach (var end in neighbours[start]) matrix[start, end] = true;
        return matrix;
    }
}
```

### Go

```go
package main

import "slices"

type edge struct{ end, weight int }

// graph is an undirected weighted graph: graph[v] lists the edges at v.
type graph [][]edge

// addEdge stores the edge in both directions.
func (g graph) addEdge(start, end, weight int) {
	g[start] = append(g[start], edge{end, weight})
	g[end] = append(g[end], edge{start, weight})
}

// matrix returns the weights as a table, with 0 where there is no edge.
func (g graph) matrix() [][]int {
	table := make([][]int, len(g))
	for start, edges := range g {
		table[start] = make([]int, len(g))
		for _, e := range edges {
			table[start][e.end] = e.weight
		}
	}
	return table
}

// check panics when a condition does not hold.
func check(condition bool) {
	if !condition {
		panic("check failed")
	}
}

func main() {
	g := make(graph, 4)
	g.addEdge(0, 1, 1)
	g.addEdge(0, 2, 1)
	g.addEdge(1, 2, 1)
	g.addEdge(2, 3, 5)
	check(len(g[2]) == 3)
	check(slices.Equal(g.matrix()[2], []int{1, 1, 0, 5}))
}
```

### Java

```java
import java.util.*;

public class Main {
    private final Map<String, List<String>> neighbours = new HashMap<>();

    /** Adds an undirected edge, creating the vertices when needed. */
    void addEdge(String start, String end) {
        neighbours.computeIfAbsent(start, key -> new ArrayList<>()).add(end);
        neighbours.computeIfAbsent(end, key -> new ArrayList<>()).add(start);
    }

    /** Returns whether an edge joins the two vertices. */
    boolean hasEdge(String start, String end) {
        return neighbours.getOrDefault(start, List.of()).contains(end);
    }

    /** Returns the number of edges at a vertex. */
    int degree(String vertex) {
        return neighbours.getOrDefault(vertex, List.of()).size();
    }

    /** Throws when a condition does not hold. */
    static void check(boolean condition) {
        if (!condition) throw new AssertionError("check failed");
    }

    public static void main(String[] args) {
        Main graph = new Main();
        graph.addEdge("Delhi", "Agra");
        graph.addEdge("Delhi", "Jaipur");
        graph.addEdge("Agra", "Jaipur");
        graph.addEdge("Jaipur", "Udaipur");
        check(graph.hasEdge("Udaipur", "Jaipur") && !graph.hasEdge("Delhi", "Udaipur"));
        check(graph.degree("Jaipur") == 3 && graph.degree("Pune") == 0);
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';

class Graph {
  #neighbours = new Map();

  /** Adds an undirected edge, creating the vertices when needed. */
  addEdge(start, end, weight = 1) {
    for (const [from, to] of [[start, end], [end, start]]) {
      if (!this.#neighbours.has(from)) this.#neighbours.set(from, new Map());
      this.#neighbours.get(from).set(to, weight);
    }
  }

  /** Returns the weight of an edge, or undefined when there is none. */
  weight(start, end) {
    return this.#neighbours.get(start)?.get(end);
  }

  /** Returns the neighbours of a vertex. */
  neighbours(vertex) {
    return [...(this.#neighbours.get(vertex)?.keys() ?? [])];
  }
}

const graph = new Graph();
graph.addEdge(0, 1);
graph.addEdge(0, 2);
graph.addEdge(1, 2);
graph.addEdge(2, 3, 5);
assert.deepEqual(graph.neighbours(2), [0, 1, 3]);
assert.equal(graph.weight(3, 2), 5);
assert.equal(graph.weight(0, 3), undefined);
```

### Rust

```rust
/// Undirected weighted graph: neighbours[v] lists (end, weight).
struct Graph {
    neighbours: Vec<Vec<(usize, i32)>>,
}

impl Graph {
    /// Creates the vertices without edges.
    fn new(vertex_count: usize) -> Self {
        Graph { neighbours: vec![Vec::new(); vertex_count] }
    }

    /// Stores the edge in both directions.
    fn add_edge(&mut self, start: usize, end: usize, weight: i32) {
        self.neighbours[start].push((end, weight));
        self.neighbours[end].push((start, weight));
    }

    /// Returns the weights as a table, with None where there is no edge.
    fn to_matrix(&self) -> Vec<Vec<Option<i32>>> {
        let count = self.neighbours.len();
        let mut matrix = vec![vec![None; count]; count];
        for (start, edges) in self.neighbours.iter().enumerate() {
            for &(end, weight) in edges {
                matrix[start][end] = Some(weight);
            }
        }
        matrix
    }
}

fn main() {
    let mut graph = Graph::new(4);
    for (start, end, weight) in [(0, 1, 1), (0, 2, 1), (1, 2, 1), (2, 3, 5)] {
        graph.add_edge(start, end, weight);
    }
    assert_eq!(graph.neighbours[2].len(), 3);
    assert_eq!(graph.to_matrix()[2], [Some(1), Some(1), None, Some(5)]);
}
```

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
