---
slug: depth-first-search
kind: concept
title: Depth-first search
summary: Follows one path as deep as possible before backing up; the basis for cycle detection, ordering and connectivity.
type: algorithm
aliases: [dfs]
complexity:
  adjacency-list: {time: "O(V + E)", space: "O(V)"}
  adjacency-matrix: {time: "O(V^2)", space: "O(V)"}
prerequisites: [graph-representation, recursion, stack]
related: [breadth-first-search]
tags: [graphs, recursion, searching]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

Exploring a maze: keep walking until you hit a dead end, return to the last junction, and try the next way. Chalk marks stop you from going round in circles.

## How it works

1. Mark the vertex as visited.
2. For each unvisited neighbour, search from it before looking at the next neighbour.
3. When no neighbour is left, the vertex is finished, and you go back.

**Three states** make DFS powerful:

| State | Meaning |
| --- | --- |
| new | not seen yet |
| active | started but not finished, so it is on the current path |
| finished | everything reachable from it is done |

**Edge types in a directed graph**, decided when the edge u -> v is looked at:

| Type | v is |
| --- | --- |
| tree edge | new |
| back edge | active, so there is a cycle |
| forward edge | finished, and started after u |
| cross edge | finished, and started before u |

An undirected DFS has only tree edges and back edges.

**Times.** Give each vertex an entry and exit time. The intervals of two vertices are either nested, meaning one is an ancestor of the other, or completely separate. They never partly overlap.

## Operations and complexity

Each vertex is started once and each edge checked once or twice: O(V + E) with an adjacency list. The stack can hold O(V) vertices on a long path.

## Implementation

```python
"""Depth-first search: iterative visit order, components, and directed cycle detection."""

NEW, ACTIVE, FINISHED = range(3)


def visit_order(neighbours, start):
    """Return the vertices reachable from start in depth-first order, without recursion."""
    visited, order, waiting = set(), [], [start]
    while waiting:
        vertex = waiting.pop()
        if vertex in visited:
            continue
        visited.add(vertex)
        order.append(vertex)
        waiting.extend(reversed(neighbours[vertex]))  # so the first neighbour is popped first
    return order


def connected_components(neighbours):
    """Return a list of vertex sets, one per component of an undirected graph."""
    components, seen = [], set()
    for vertex in neighbours:
        if vertex not in seen:
            component = set(visit_order(neighbours, vertex))
            components.append(component)
            seen |= component
    return components


def has_directed_cycle(neighbours):
    """Return whether the directed graph contains a cycle."""
    state = {vertex: NEW for vertex in neighbours}

    def reaches_active(vertex):
        """Search from vertex; return whether an edge to an active vertex is found."""
        state[vertex] = ACTIVE
        for neighbour in neighbours[vertex]:
            if state[neighbour] == ACTIVE:
                return True
            if state[neighbour] == NEW and reaches_active(neighbour):
                return True
        state[vertex] = FINISHED
        return False

    return any(state[vertex] == NEW and reaches_active(vertex) for vertex in neighbours)


graph = {0: [1, 2], 1: [0, 3], 2: [0, 3], 3: [1, 2], 4: [5], 5: [4]}
assert visit_order(graph, 0) == [0, 1, 3, 2]
assert connected_components(graph) == [{0, 1, 2, 3}, {4, 5}]
assert has_directed_cycle({0: [1], 1: [2], 2: [0]})
assert not has_directed_cycle({0: [1, 2], 1: [3], 2: [3], 3: []})
```

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>
#include <stdbool.h>

enum { VERTEX_COUNT = 4 };

typedef enum { NEW, ACTIVE, FINISHED } State;

/* Searches from vertex; returns whether an edge leads back to an active vertex. */
static bool reaches_active(bool edge[VERTEX_COUNT][VERTEX_COUNT], int vertex, State state[VERTEX_COUNT]) {
    state[vertex] = ACTIVE;
    for (int next = 0; next < VERTEX_COUNT; next++) {
        if (!edge[vertex][next] || state[next] == FINISHED) continue;
        if (state[next] == ACTIVE || reaches_active(edge, next, state)) return true;
    }
    state[vertex] = FINISHED;
    return false;
}

/* Returns whether the directed graph contains a cycle. */
bool has_cycle(bool edge[VERTEX_COUNT][VERTEX_COUNT]) {
    State state[VERTEX_COUNT] = {NEW};
    for (int vertex = 0; vertex < VERTEX_COUNT; vertex++)
        if (state[vertex] == NEW && reaches_active(edge, vertex, state)) return true;
    return false;
}

int main(void) {
    bool edge[VERTEX_COUNT][VERTEX_COUNT] = {{0, 1, 1, 0}, {0, 0, 0, 1}, {0, 0, 0, 1}, {0, 0, 0, 0}};
    assert(!has_cycle(edge));
    edge[3][0] = true;
    assert(has_cycle(edge));
    return 0;
}
```

### C++

```cpp
#include <cassert>
#include <vector>

using Graph = std::vector<std::vector<int>>;

/// Returns the vertices reachable from start in depth-first order, without recursion.
std::vector<int> visit_order(const Graph& graph, int start) {
    std::vector<bool> visited(graph.size());
    std::vector<int> order, waiting{start};
    while (!waiting.empty()) {
        int vertex = waiting.back();
        waiting.pop_back();
        if (visited[vertex]) continue;
        visited[vertex] = true;
        order.push_back(vertex);
        // Reversed, so that the first neighbour is taken first.
        waiting.insert(waiting.end(), graph[vertex].rbegin(), graph[vertex].rend());
    }
    return order;
}

/// Returns the number of connected components of an undirected graph.
int count_components(const Graph& graph) {
    std::vector<bool> seen(graph.size());
    int components = 0;
    for (std::size_t start = 0; start < graph.size(); ++start) {
        if (seen[start]) continue;
        ++components;
        for (int vertex : visit_order(graph, static_cast<int>(start))) seen[vertex] = true;
    }
    return components;
}

int main() {
    Graph graph{{1, 2}, {0, 3}, {0, 3}, {1, 2}, {5}, {4}};
    assert((visit_order(graph, 0) == std::vector{0, 1, 3, 2}));
    assert(count_components(graph) == 2);
}
```

### C# (.NET)

```csharp
using static Algorithms;

Check(HasCycle([[1], [2], [0]]));
Check(!HasCycle([[1, 2], [3], [3], []]));

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}

static class Algorithms
{
    // Returns whether the directed graph contains a cycle.
    public static bool HasCycle(int[][] graph)
    {
        var active = new HashSet<int>(); // vertices on the current path
        var finished = new HashSet<int>();

        // Searches from vertex; returns whether an active vertex is reached.
        bool ReachesActive(int vertex)
        {
            if (finished.Contains(vertex)) return false;
            if (!active.Add(vertex)) return true;
            if (graph[vertex].Any(ReachesActive)) return true;
            active.Remove(vertex);
            finished.Add(vertex);
            return false;
        }

        return Enumerable.Range(0, graph.Length).Any(ReachesActive);
    }
}
```

### Go

```go
package main

import "slices"

// visitOrder returns the vertices reachable from start in depth-first order.
func visitOrder(graph [][]int, start int) []int {
	visited := make([]bool, len(graph))
	var order []int
	var visit func(vertex int)
	visit = func(vertex int) {
		visited[vertex] = true
		order = append(order, vertex)
		for _, next := range graph[vertex] {
			if !visited[next] {
				visit(next)
			}
		}
	}
	visit(start)
	return order
}

// floodFill gives the area joined to a grid cell a new colour.
func floodFill(grid [][]byte, row, column int, colour byte) {
	old := grid[row][column]
	if old == colour {
		return
	}
	grid[row][column] = colour
	for _, step := range [][2]int{{-1, 0}, {1, 0}, {0, -1}, {0, 1}} {
		r, c := row+step[0], column+step[1]
		if r >= 0 && r < len(grid) && c >= 0 && c < len(grid[r]) && grid[r][c] == old {
			floodFill(grid, r, c, colour)
		}
	}
}

// check panics when a condition does not hold.
func check(condition bool) {
	if !condition {
		panic("check failed")
	}
}

func main() {
	graph := [][]int{{1, 2}, {0, 3}, {0, 3}, {1, 2}}
	check(slices.Equal(visitOrder(graph, 0), []int{0, 1, 3, 2}))
	grid := [][]byte{[]byte("aab"), []byte("bab")}
	floodFill(grid, 0, 0, 'x')
	check(string(grid[0]) == "xxb" && string(grid[1]) == "bxb")
}
```

### Java

```java
import java.util.*;

public class Main {
    private enum State { NEW, ACTIVE, FINISHED }

    /** Returns whether the directed graph contains a cycle. */
    static boolean hasCycle(int[][] graph) {
        State[] state = new State[graph.length];
        Arrays.fill(state, State.NEW);
        for (int vertex = 0; vertex < graph.length; vertex++) {
            if (state[vertex] == State.NEW && reachesActive(graph, vertex, state)) return true;
        }
        return false;
    }

    /** Searches from vertex; returns whether an edge leads back to an active vertex. */
    private static boolean reachesActive(int[][] graph, int vertex, State[] state) {
        state[vertex] = State.ACTIVE;
        for (int next : graph[vertex]) {
            if (state[next] == State.ACTIVE) return true;
            if (state[next] == State.NEW && reachesActive(graph, next, state)) return true;
        }
        state[vertex] = State.FINISHED;
        return false;
    }

    /** Throws when a condition does not hold. */
    static void check(boolean condition) {
        if (!condition) throw new AssertionError("check failed");
    }

    public static void main(String[] args) {
        check(hasCycle(new int[][] {{1}, {2}, {0}}));
        check(!hasCycle(new int[][] {{1, 2}, {3}, {3}, {}}));
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';

/** Yields the vertices reachable from start in depth-first order. */
function* visit(graph, start, visited = new Set()) {
  visited.add(start);
  yield start;
  for (const next of graph[start]) {
    if (!visited.has(next)) yield* visit(graph, next, visited);
  }
}

/** Returns the connected components of an undirected graph. */
function components(graph) {
  const visited = new Set();
  const found = [];
  for (const vertex of graph.keys()) {
    if (!visited.has(vertex)) found.push([...visit(graph, vertex, visited)]);
  }
  return found;
}

const graph = [[1, 2], [0, 3], [0, 3], [1, 2], [5], [4]];
assert.deepEqual([...visit(graph, 0)], [0, 1, 3, 2]);
assert.deepEqual(components(graph), [[0, 1, 3, 2], [4, 5]]);
```

### Rust

```rust
#[derive(Clone, Copy, PartialEq)]
enum State {
    New,
    Active,
    Finished,
}

/// Searches from vertex; returns whether an edge leads back to an active vertex.
fn reaches_active(graph: &[Vec<usize>], vertex: usize, state: &mut [State]) -> bool {
    state[vertex] = State::Active;
    for &next in &graph[vertex] {
        if state[next] == State::Active || (state[next] == State::New && reaches_active(graph, next, state)) {
            return true;
        }
    }
    state[vertex] = State::Finished;
    false
}

/// Returns whether the directed graph contains a cycle.
fn has_cycle(graph: &[Vec<usize>]) -> bool {
    let mut state = vec![State::New; graph.len()];
    (0..graph.len()).any(|vertex| state[vertex] == State::New && reaches_active(graph, vertex, &mut state))
}

fn main() {
    assert!(has_cycle(&[vec![1], vec![2], vec![0]]));
    assert!(!has_cycle(&[vec![1, 2], vec![3], vec![3], vec![]]));
}
```

## Variants

- **Topological sort**: reverse order of finishing times.
- **Strongly connected components**: Kosaraju and Tarjan.
- **Bridges and articulation points**: track the earliest vertex each subtree can reach.
- **Flood fill**: DFS on a grid.
- **Iterative deepening**: DFS with a growing depth limit. Finds shortest paths using little memory.
- **Backtracking**: DFS over choices, undoing each one on the way back.

## When to use / signals in a problem

- Reachability, components, cycles, dependencies.
- Exploring every path or arrangement.
- Problems on subtrees.
- Not for shortest paths. Use BFS or Dijkstra.

## Pitfalls

- Python's recursion limit, on graphs with long paths. Use an explicit stack.
- In an undirected graph, the edge back to the parent is not a cycle. Skip it once.
- Two states are not enough for directed cycles: reaching a finished vertex is not a cycle, as the last assertion shows.
- Pushing all neighbours on a stack and marking them at once gives an order that is not depth-first. Mark when popping, as above.

## Notes

The total cost over all components is still O(V + E), not multiplied by the number of components. The number of times DFS restarts equals the number of components in an undirected graph, but not the number of strongly connected components in a directed one.
