---
slug: maximum-flow
kind: concept
title: Maximum flow
summary: Finds the most that can be sent from a source to a sink through edges with limited capacity, and the matching minimum cut.
type: algorithm
aliases: [max flow, ford-fulkerson, edmonds-karp, min cut]
complexity:
  edmonds-karp: {time: "O(V * E^2)", space: "O(V^2)"}
  ford-fulkerson: {time: "O(E * F)", space: "O(V^2)"}
prerequisites: [breadth-first-search]
tags: [graphs]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

Water pipes of different widths join a reservoir to a city. How much water per second can arrive? Keep finding a route with spare room and send as much as its narrowest pipe allows. Sometimes you must redirect water that was already sent.

## How it works

A valid flow never exceeds an edge's capacity, and at every vertex except the source and sink, what comes in goes out.

**Residual graph.** For each edge it stores what can still change:

- forward: capacity still unused
- backward: flow that could be cancelled, equal to the flow already sent

**Ford-Fulkerson method**

1. Find a path from source to sink in the residual graph (an augmenting path).
2. Its bottleneck is the smallest residual capacity on it.
3. Subtract the bottleneck going forward and add it going backward.
4. Stop when there is no such path.

**Edmonds-Karp** is this method with BFS, so it always takes a path with the fewest edges.

For S->A 3, S->B 2, A->B 1, A->T 2, B->T 3:

| Path | Bottleneck | Total |
| --- | --- | --- |
| S, A, T | 2 | 2 |
| S, B, T | 2 | 4 |
| S, A, B, T | 1 | 5 |

**Why backward edges matter.** A path chosen early may block a better plan. Going backward along an edge cancels part of that choice, so no early decision is final.

**Max-flow min-cut theorem.** A cut splits the vertices into a source side and a sink side, and its capacity is the total of the edges from the first to the second. The maximum flow equals the minimum cut. When no augmenting path is left, the vertices still reachable from the source form the source side of a minimum cut. In the example, no vertex can be reached from S any more, so the cut is S->A and S->B with capacity 3 + 2 = 5.

## Operations and complexity

| Algorithm | Time |
| --- | --- |
| Ford-Fulkerson, whole-number capacities | O(E * F), where F is the maximum flow |
| Edmonds-Karp | O(V * E^2) |
| Dinic | O(V^2 * E), and O(E sqrt(V)) for bipartite matching |
| Push-relabel | O(V^2 * E) or O(V^3), depending on the version |

## Implementation

```python
"""Edmonds-Karp maximum flow, returning the flow value and a minimum cut."""

from collections import deque


def search_residual(residual, source):
    """Return {vertex: previous vertex} for everything reachable with spare capacity."""
    came_from = {source: None}
    waiting = deque([source])
    while waiting:
        vertex = waiting.popleft()
        for neighbour, spare in residual[vertex].items():
            if spare > 0 and neighbour not in came_from:
                came_from[neighbour] = vertex
                waiting.append(neighbour)
    return came_from


def push_along_path(residual, came_from, sink):
    """Send the bottleneck along the found path and return its size."""
    steps, vertex = [], sink
    while came_from[vertex] is not None:
        steps.append((came_from[vertex], vertex))
        vertex = came_from[vertex]
    bottleneck = min(residual[start][end] for start, end in steps)
    for start, end in steps:
        residual[start][end] -= bottleneck
        residual[end][start] += bottleneck
    return bottleneck


def maximum_flow(vertices, edges, source, sink):
    """Return (flow value, source side of a minimum cut).

    edges is a list of (start, end, capacity).
    """
    residual = {vertex: {} for vertex in vertices}
    for start, end, capacity in edges:
        residual[start][end] = residual[start].get(end, 0) + capacity
        residual[end].setdefault(start, 0)
    total = 0
    while True:
        came_from = search_residual(residual, source)
        if sink not in came_from:
            return total, set(came_from)
        total += push_along_path(residual, came_from, sink)


pipes = [("S", "A", 3), ("S", "B", 2), ("A", "B", 1), ("A", "T", 2), ("B", "T", 3)]
assert maximum_flow("SABT", pipes, "S", "T") == (5, {"S"})

# Bipartite matching: workers 1 and 2, jobs x and y; worker 1 can do only x.
matching = [("S", "1", 1), ("S", "2", 1), ("1", "x", 1), ("2", "x", 1), ("2", "y", 1), ("x", "T", 1), ("y", "T", 1)]
assert maximum_flow("S12xyT", matching, "S", "T")[0] == 2
```

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>
#include <limits.h>
#include <stdbool.h>

enum { VERTEX_COUNT = 6 };

/* Fills previous with a shortest path from source; returns whether sink is reachable. */
static bool find_path(int residual[VERTEX_COUNT][VERTEX_COUNT], int source, int sink, int previous[VERTEX_COUNT]) {
    int queue[VERTEX_COUNT], front = 0, rear = 0;
    for (int vertex = 0; vertex < VERTEX_COUNT; vertex++) previous[vertex] = -1;
    previous[source] = source;
    queue[rear++] = source;
    while (front < rear) {
        int vertex = queue[front++];
        for (int next = 0; next < VERTEX_COUNT; next++) {
            if (residual[vertex][next] == 0 || previous[next] >= 0) continue;
            previous[next] = vertex;
            queue[rear++] = next;
        }
    }
    return previous[sink] >= 0;
}

/* Edmonds-Karp: returns the maximum flow; residual starts as the capacities. */
int maximum_flow(int residual[VERTEX_COUNT][VERTEX_COUNT], int source, int sink) {
    int previous[VERTEX_COUNT], total = 0;
    while (find_path(residual, source, sink, previous)) {
        int amount = INT_MAX;
        for (int end = sink; end != source; end = previous[end])
            if (residual[previous[end]][end] < amount) amount = residual[previous[end]][end];
        for (int end = sink; end != source; end = previous[end]) {
            residual[previous[end]][end] -= amount;
            residual[end][previous[end]] += amount; /* allows a later path to undo this one */
        }
        total += amount;
    }
    return total;
}

int main(void) {
    int edges[][3] = {{0, 1, 16}, {0, 2, 13}, {1, 3, 12}, {2, 1, 4}, {2, 4, 14},
                      {3, 2, 9}, {3, 5, 20}, {4, 3, 7}, {4, 5, 4}};
    int residual[VERTEX_COUNT][VERTEX_COUNT] = {0};
    for (int index = 0; index < 9; index++) residual[edges[index][0]][edges[index][1]] = edges[index][2];
    assert(maximum_flow(residual, 0, 5) == 23);
    return 0;
}
```

### C++

```cpp
#include <algorithm>
#include <cassert>
#include <limits>
#include <queue>
#include <vector>

using Matrix = std::vector<std::vector<int>>;

/// Returns, for each vertex, the one before it on a shortest path from source, or -1.
std::vector<int> search(const Matrix& residual, int source) {
    std::vector<int> previous(residual.size(), -1);
    std::queue<int> waiting({source});
    previous[source] = source;
    while (!waiting.empty()) {
        const int vertex = waiting.front();
        waiting.pop();
        for (int next = 0; next < static_cast<int>(residual.size()); ++next) {
            if (residual[vertex][next] == 0 || previous[next] != -1) continue;
            previous[next] = vertex;
            waiting.push(next);
        }
    }
    return previous;
}

/// Edmonds-Karp: returns the maximum flow; residual starts as the capacities.
int maximum_flow(Matrix residual, int source, int sink) {
    int total = 0;
    for (auto previous = search(residual, source); previous[sink] != -1; previous = search(residual, source)) {
        int amount = std::numeric_limits<int>::max();
        for (int end = sink; end != source; end = previous[end])
            amount = std::min(amount, residual[previous[end]][end]);
        for (int end = sink; end != source; end = previous[end]) {
            residual[previous[end]][end] -= amount;
            residual[end][previous[end]] += amount;  // allows a later path to undo this one
        }
        total += amount;
    }
    return total;
}

int main() {
    Matrix capacity{{0, 16, 13, 0, 0, 0}, {0, 0, 0, 12, 0, 0}, {0, 4, 0, 0, 14, 0},
                    {0, 0, 9, 0, 0, 20}, {0, 0, 0, 7, 0, 4}, {0, 0, 0, 0, 0, 0}};
    assert(maximum_flow(capacity, 0, 5) == 23);
    assert(maximum_flow(capacity, 5, 0) == 0);
}
```

### C# (.NET)

```csharp
using static Algorithms;

int[][] capacity = [[0, 16, 13, 0, 0, 0], [0, 0, 0, 12, 0, 0], [0, 4, 0, 0, 14, 0],
    [0, 0, 9, 0, 0, 20], [0, 0, 0, 7, 0, 4], [0, 0, 0, 0, 0, 0]];
Check(MaximumFlow(capacity, 0, 5) == 23);

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}

static class Algorithms
{
    // Edmonds-Karp: returns the maximum flow; residual starts as the capacities and is changed.
    public static int MaximumFlow(int[][] residual, int source, int sink)
    {
        var total = 0;
        while (FindPath(residual, source, sink) is { } path)
        {
            var amount = path.Min(edge => residual[edge.Start][edge.End]);
            foreach (var (start, end) in path)
            {
                residual[start][end] -= amount;
                residual[end][start] += amount; // allows a later path to undo this one
            }
            total += amount;
        }
        return total;
    }

    // Returns the edges of a shortest path with free capacity, or null.
    private static List<(int Start, int End)>? FindPath(int[][] residual, int source, int sink)
    {
        var previous = new Dictionary<int, int> { [source] = source };
        var waiting = new Queue<int>([source]);
        while (waiting.TryDequeue(out var vertex))
            for (var next = 0; next < residual.Length; next++)
                if (residual[vertex][next] > 0 && previous.TryAdd(next, vertex)) waiting.Enqueue(next);
        if (!previous.ContainsKey(sink)) return null;
        var path = new List<(int, int)>();
        for (var end = sink; end != source; end = previous[end]) path.Add((previous[end], end));
        return path;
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

// findPath returns, for each vertex, the one before it on a shortest path, or -1.
func findPath(residual [][]int, source int) []int {
	previous := slices.Repeat([]int{-1}, len(residual))
	previous[source] = source
	for waiting := []int{source}; len(waiting) > 0; waiting = waiting[1:] {
		for next, free := range residual[waiting[0]] {
			if free > 0 && previous[next] < 0 {
				previous[next] = waiting[0]
				waiting = append(waiting, next)
			}
		}
	}
	return previous
}

// maximumFlow uses Edmonds-Karp; residual starts as the capacities and is changed.
func maximumFlow(residual [][]int, source, sink int) int {
	total := 0
	for {
		previous := findPath(residual, source)
		if previous[sink] < 0 {
			return total
		}
		amount := math.MaxInt
		for end := sink; end != source; end = previous[end] {
			amount = min(amount, residual[previous[end]][end])
		}
		for end := sink; end != source; end = previous[end] {
			residual[previous[end]][end] -= amount
			residual[end][previous[end]] += amount // allows a later path to undo this one
		}
		total += amount
	}
}

// check panics when a condition does not hold.
func check(condition bool) {
	if !condition {
		panic("check failed")
	}
}

func main() {
	capacity := [][]int{{0, 16, 13, 0, 0, 0}, {0, 0, 0, 12, 0, 0}, {0, 4, 0, 0, 14, 0},
		{0, 0, 9, 0, 0, 20}, {0, 0, 0, 7, 0, 4}, {0, 0, 0, 0, 0, 0}}
	check(maximumFlow(capacity, 0, 5) == 23)
}
```

### Java

```java
import java.util.*;

public class Main {
    /** Returns, for each vertex, the one before it on a shortest path from source, or -1. */
    private static int[] findPath(int[][] residual, int source) {
        int[] previous = new int[residual.length];
        Arrays.fill(previous, -1);
        previous[source] = source;
        Deque<Integer> waiting = new ArrayDeque<>(List.of(source));
        while (!waiting.isEmpty()) {
            int vertex = waiting.remove();
            for (int next = 0; next < residual.length; next++) {
                if (residual[vertex][next] == 0 || previous[next] >= 0) continue;
                previous[next] = vertex;
                waiting.add(next);
            }
        }
        return previous;
    }

    /** Edmonds-Karp: returns the maximum flow; residual starts as the capacities and is changed. */
    static int maximumFlow(int[][] residual, int source, int sink) {
        int total = 0;
        while (true) {
            int[] previous = findPath(residual, source);
            if (previous[sink] < 0) return total;
            int amount = Integer.MAX_VALUE;
            for (int end = sink; end != source; end = previous[end]) {
                amount = Math.min(amount, residual[previous[end]][end]);
            }
            for (int end = sink; end != source; end = previous[end]) {
                residual[previous[end]][end] -= amount;
                residual[end][previous[end]] += amount; // allows a later path to undo this one
            }
            total += amount;
        }
    }

    /** Throws when a condition does not hold. */
    static void check(boolean condition) {
        if (!condition) throw new AssertionError("check failed");
    }

    public static void main(String[] args) {
        int[][] capacity = {{0, 16, 13, 0, 0, 0}, {0, 0, 0, 12, 0, 0}, {0, 4, 0, 0, 14, 0},
            {0, 0, 9, 0, 0, 20}, {0, 0, 0, 7, 0, 4}, {0, 0, 0, 0, 0, 0}};
        check(maximumFlow(capacity, 0, 5) == 23);
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';

/** Returns the edges of a shortest path with free capacity, or null. */
function findPath(residual, source, sink) {
  const previous = new Map([[source, null]]);
  for (const vertex of previous.keys()) { // the loop also visits keys added on the way
    residual[vertex].forEach((free, next) => {
      if (free > 0 && !previous.has(next)) previous.set(next, vertex);
    });
  }
  if (!previous.has(sink)) return null;
  const path = [];
  for (let end = sink; end !== source; end = previous.get(end)) path.push([previous.get(end), end]);
  return path;
}

/** Edmonds-Karp: returns the maximum flow for a matrix of capacities. */
function maximumFlow(capacity, source, sink) {
  const residual = capacity.map((row) => [...row]);
  let total = 0;
  for (let path = findPath(residual, source, sink); path; path = findPath(residual, source, sink)) {
    const amount = Math.min(...path.map(([start, end]) => residual[start][end]));
    for (const [start, end] of path) {
      residual[start][end] -= amount;
      residual[end][start] += amount; // allows a later path to undo this one
    }
    total += amount;
  }
  return total;
}

const capacity = [[0, 16, 13, 0, 0, 0], [0, 0, 0, 12, 0, 0], [0, 4, 0, 0, 14, 0],
  [0, 0, 9, 0, 0, 20], [0, 0, 0, 7, 0, 4], [0, 0, 0, 0, 0, 0]];
assert.equal(maximumFlow(capacity, 0, 5), 23);
assert.equal(maximumFlow(capacity, 5, 0), 0);
```

### Rust

```rust
use std::collections::VecDeque;

/// Returns the edges of a shortest path with free capacity.
fn find_path(residual: &[Vec<u32>], source: usize, sink: usize) -> Option<Vec<(usize, usize)>> {
    let mut previous = vec![None; residual.len()];
    let mut waiting = VecDeque::from([source]);
    while let Some(vertex) = waiting.pop_front() {
        for (next, &free) in residual[vertex].iter().enumerate() {
            if free > 0 && next != source && previous[next].is_none() {
                previous[next] = Some(vertex);
                waiting.push_back(next);
            }
        }
    }
    let (mut path, mut end) = (Vec::new(), sink);
    while end != source {
        let start = previous[end]?; // None: the sink was not reached
        path.push((start, end));
        end = start;
    }
    Some(path)
}

/// Edmonds-Karp: returns the maximum flow; residual starts as the capacities.
fn maximum_flow(mut residual: Vec<Vec<u32>>, source: usize, sink: usize) -> u32 {
    let mut total = 0;
    while let Some(path) = find_path(&residual, source, sink) {
        let amount = path.iter().map(|&(start, end)| residual[start][end]).min().unwrap_or(0);
        for (start, end) in path {
            residual[start][end] -= amount;
            residual[end][start] += amount; // allows a later path to undo this one
        }
        total += amount;
    }
    total
}

fn main() {
    let mut capacity = vec![vec![0; 6]; 6];
    for (start, end, limit) in [(0, 1, 16), (0, 2, 13), (1, 3, 12), (2, 1, 4), (2, 4, 14), (3, 2, 9), (3, 5, 20), (4, 3, 7), (4, 5, 4)] {
        capacity[start][end] = limit;
    }
    assert_eq!(maximum_flow(capacity, 0, 5), 23);
}
```

## Variants

- **Bipartite matching**: connect the source to one side and the other side to the sink, all with capacity 1.
- **Several sources or sinks**: add one super source or super sink with unlimited capacity.
- **Vertex capacities**: split a vertex into an in-part and an out-part joined by an edge with that capacity.
- **Edge-disjoint paths**: set all capacities to 1. The flow is the number of such paths.
- **Minimum-cost flow**: also gives each unit of flow a price.

## When to use / signals in a problem

- Assigning people to jobs, or seats to guests with limits.
- "Fewest edges to remove to separate s from t": minimum cut.
- Choosing a set of items with penalties for separating related ones.
- Throughput of networks, traffic and supply chains.

## Pitfalls

- Leaving out backward edges. The result can then be too small.
- Overwriting capacity when two edges join the same pair. Add them.
- Ford-Fulkerson with poorly chosen paths can take F rounds, and may never finish with irrational capacities.
- For the minimum cut, search the final residual graph, not the original.

## Notes

If all capacities are whole numbers, some maximum flow uses only whole numbers. This is why matching by flow works. In a bipartite graph, the size of the largest matching equals the size of the smallest vertex cover (Konig's theorem), which follows from max-flow min-cut.
