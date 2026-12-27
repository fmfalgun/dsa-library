---
slug: breadth-first-search
kind: concept
title: Breadth-first search
summary: Explores a graph level by level with a queue, which finds shortest paths when all edges cost the same.
type: algorithm
aliases: [bfs]
complexity:
  adjacency-list: {time: "O(V + E)", space: "O(V)"}
  adjacency-matrix: {time: "O(V^2)", space: "O(V)"}
prerequisites: [graph-representation, queue]
tags: [graphs, shortest-paths, searching]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

Drop a stone in water. The ripple reaches everything 1 metre away, then everything 2 metres away. BFS spreads through a graph like this: first all neighbours, then the neighbours of those.

## How it works

1. Mark the start as visited, with distance 0, and put it in a queue.
2. Take the front vertex.
3. For each unvisited neighbour: mark it, set its distance to one more, remember where you came from, and add it to the queue.
4. Repeat until the queue is empty.

For edges 0-1, 0-2, 1-3, 2-3, 3-4, starting at 0:

| Vertex taken | Newly added | Queue after |
| --- | --- | --- |
| 0 | 1, 2 (distance 1) | 1, 2 |
| 1 | 3 (distance 2) | 2, 3 |
| 2 | none | 3 |
| 3 | 4 (distance 3) | 4 |
| 4 | none | empty |

**Why it finds shortest paths.** The queue always holds vertices of at most two neighbouring distances, d and then d + 1. So vertices leave the queue in order of distance, and a vertex is first reached along a path with the fewest edges.

**Rebuilding the path**: follow the remembered parents back from the target, then reverse.

## Operations and complexity

Each vertex enters the queue once, and each edge is checked once (directed) or twice (undirected). So O(V + E) with an adjacency list, or O(V^2) with a matrix. The queue and the visited record need O(V).

## Implementation

```python
"""Breadth-first search: shortest path by number of edges, and multi-source distances."""

from collections import deque


def shortest_path(neighbours, start, target):
    """Return the vertices of a path with the fewest edges, or None if unreachable."""
    came_from = {start: None}  # also serves as the visited record
    waiting = deque([start])
    while waiting:
        vertex = waiting.popleft()
        if vertex == target:
            return trace_back(came_from, target)
        for neighbour in neighbours[vertex]:
            if neighbour not in came_from:
                came_from[neighbour] = vertex
                waiting.append(neighbour)
    return None


def trace_back(came_from, target):
    """Return the path from the start to target using the recorded parents."""
    path = []
    vertex = target
    while vertex is not None:
        path.append(vertex)
        vertex = came_from[vertex]
    return path[::-1]


def distances_from(neighbours, sources):
    """Return {vertex: edges to the nearest source} for every reachable vertex."""
    distance = {source: 0 for source in sources}
    waiting = deque(sources)
    while waiting:
        vertex = waiting.popleft()
        for neighbour in neighbours[vertex]:
            if neighbour not in distance:
                distance[neighbour] = distance[vertex] + 1
                waiting.append(neighbour)
    return distance


graph = {0: [1, 2], 1: [0, 3], 2: [0, 3], 3: [1, 2, 4], 4: [3], 5: []}
assert shortest_path(graph, 0, 4) == [0, 1, 3, 4]
assert shortest_path(graph, 0, 5) is None
assert distances_from(graph, [0]) == {0: 0, 1: 1, 2: 1, 3: 2, 4: 3}
assert distances_from(graph, [0, 4])[3] == 1
```

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>
#include <stdbool.h>

enum { VERTEX_COUNT = 6 };

/* Fills distance with the edges from source to each vertex, or -1 if unreachable. */
void bfs(bool joined[VERTEX_COUNT][VERTEX_COUNT], int source, int distance[VERTEX_COUNT]) {
    int queue[VERTEX_COUNT], front = 0, rear = 0;
    for (int vertex = 0; vertex < VERTEX_COUNT; vertex++) distance[vertex] = -1;
    distance[source] = 0;
    queue[rear++] = source;
    while (front < rear) {
        int vertex = queue[front++];
        for (int next = 0; next < VERTEX_COUNT; next++) {
            if (!joined[vertex][next] || distance[next] >= 0) continue;
            distance[next] = distance[vertex] + 1;
            queue[rear++] = next;
        }
    }
}

int main(void) {
    int edges[][2] = {{0, 1}, {0, 2}, {1, 3}, {2, 3}, {3, 4}}, expected[] = {0, 1, 1, 2, 3, -1};
    bool joined[VERTEX_COUNT][VERTEX_COUNT] = {0};
    for (int index = 0; index < 5; index++)
        joined[edges[index][0]][edges[index][1]] = joined[edges[index][1]][edges[index][0]] = true;
    int distance[VERTEX_COUNT];
    bfs(joined, 0, distance);
    for (int vertex = 0; vertex < VERTEX_COUNT; vertex++) assert(distance[vertex] == expected[vertex]);
    return 0;
}
```

### C++

```cpp
#include <algorithm>
#include <cassert>
#include <queue>
#include <vector>

using Graph = std::vector<std::vector<int>>;

/// Returns a path with the fewest edges, or an empty vector if target is unreachable.
std::vector<int> shortest_path(const Graph& graph, int start, int target) {
    std::vector<int> previous(graph.size(), -1);
    std::queue<int> waiting({start});
    previous[start] = start;
    while (!waiting.empty() && previous[target] == -1) {
        int vertex = waiting.front();
        waiting.pop();
        for (int next : graph[vertex]) {
            if (previous[next] != -1) continue;
            previous[next] = vertex;
            waiting.push(next);
        }
    }
    if (previous[target] == -1) return {};
    std::vector<int> path{target};
    while (path.back() != start) path.push_back(previous[path.back()]);
    std::reverse(path.begin(), path.end());
    return path;
}

int main() {
    Graph graph{{1, 2}, {0, 3}, {0, 3}, {1, 2, 4}, {3}, {}};
    assert((shortest_path(graph, 0, 4) == std::vector{0, 1, 3, 4}));
    assert(shortest_path(graph, 0, 5).empty());
}
```

### C# (.NET)

```csharp
using static Algorithms;

int[][] graph = [[1, 2], [0, 3], [0, 3], [1, 2, 4], [3], []];
var distance = Distances(graph, 0);
Check(distance[4] == 3 && distance[3] == 2 && !distance.ContainsKey(5));

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}

static class Algorithms
{
    // Returns the number of edges from source to every reachable vertex.
    public static Dictionary<int, int> Distances(int[][] graph, int source)
    {
        var distance = new Dictionary<int, int> { [source] = 0 };
        var waiting = new Queue<int>([source]);
        while (waiting.TryDequeue(out var vertex))
            foreach (var next in graph[vertex])
                if (distance.TryAdd(next, distance[vertex] + 1)) waiting.Enqueue(next);
        return distance;
    }
}
```

### Go

```go
package main

import "slices"

// shortestPath returns a path with the fewest edges, or nil if target is unreachable.
func shortestPath(graph [][]int, start, target int) []int {
	previous := map[int]int{start: start} // also the visited record
	for waiting := []int{start}; len(waiting) > 0; waiting = waiting[1:] {
		for _, next := range graph[waiting[0]] {
			if _, seen := previous[next]; !seen {
				previous[next] = waiting[0]
				waiting = append(waiting, next)
			}
		}
	}
	if _, reached := previous[target]; !reached {
		return nil
	}
	path := []int{target}
	for target != start {
		target = previous[target]
		path = append(path, target)
	}
	slices.Reverse(path)
	return path
}

// check panics when a condition does not hold.
func check(condition bool) {
	if !condition {
		panic("check failed")
	}
}

func main() {
	graph := [][]int{{1, 2}, {0, 3}, {0, 3}, {1, 2, 4}, {3}, {}}
	check(slices.Equal(shortestPath(graph, 0, 4), []int{0, 1, 3, 4}))
	check(shortestPath(graph, 0, 5) == nil)
}
```

### Java

```java
import java.util.*;

public class Main {
    /** Returns the edges from source to each vertex, or -1 if unreachable. */
    static int[] distances(int[][] graph, int source) {
        int[] distance = new int[graph.length];
        Arrays.fill(distance, -1);
        distance[source] = 0;
        Deque<Integer> waiting = new ArrayDeque<>(List.of(source));
        while (!waiting.isEmpty()) {
            int vertex = waiting.remove();
            for (int next : graph[vertex]) {
                if (distance[next] >= 0) continue;
                distance[next] = distance[vertex] + 1;
                waiting.add(next);
            }
        }
        return distance;
    }

    /** Throws when a condition does not hold. */
    static void check(boolean condition) {
        if (!condition) throw new AssertionError("check failed");
    }

    public static void main(String[] args) {
        int[][] graph = {{1, 2}, {0, 3}, {0, 3}, {1, 2, 4}, {3}, {}};
        check(Arrays.equals(distances(graph, 0), new int[] {0, 1, 1, 2, 3, -1}));
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';

/** Returns a path with the fewest edges, or null if target is unreachable. */
function shortestPath(graph, start, target) {
  const previous = new Map([[start, null]]);
  const waiting = [start];
  for (const vertex of waiting) { // the loop also visits items added on the way
    for (const next of graph[vertex]) {
      if (previous.has(next)) continue;
      previous.set(next, vertex);
      waiting.push(next);
    }
  }
  if (!previous.has(target)) return null;
  const path = [];
  for (let vertex = target; vertex !== null; vertex = previous.get(vertex)) path.push(vertex);
  return path.reverse();
}

const graph = [[1, 2], [0, 3], [0, 3], [1, 2, 4], [3], []];
assert.deepEqual(shortestPath(graph, 0, 4), [0, 1, 3, 4]);
assert.equal(shortestPath(graph, 0, 5), null);
```

### Rust

```rust
use std::collections::VecDeque;

/// Returns the edges from source to each vertex, or None if unreachable.
fn distances(graph: &[Vec<usize>], source: usize) -> Vec<Option<u32>> {
    let mut distance = vec![None; graph.len()];
    distance[source] = Some(0);
    let mut waiting = VecDeque::from([(source, 0)]);
    while let Some((vertex, steps)) = waiting.pop_front() {
        for &next in &graph[vertex] {
            if distance[next].is_none() {
                distance[next] = Some(steps + 1);
                waiting.push_back((next, steps + 1));
            }
        }
    }
    distance
}

fn main() {
    let graph = [vec![1, 2], vec![0, 3], vec![0, 3], vec![1, 2, 4], vec![3], vec![]];
    assert_eq!(distances(&graph, 0), [Some(0), Some(1), Some(1), Some(2), Some(3), None]);
}
```

## Variants

- **Multi-source**: start with several vertices in the queue, for "distance to the nearest X".
- **0-1 BFS**: edge weights are only 0 or 1. Use a deque: weight 0 goes to the front, weight 1 to the back.
- **Bidirectional**: search from both ends and stop when they meet. Much faster in large graphs.
- **On grids**: neighbours are the 4 or 8 cells around.
- **On states**: vertices are puzzle positions or words, created as needed.
- **Level by level**: process `len(queue)` items per round when you need to know where a level ends.

## When to use / signals in a problem

- "Fewest steps", "minimum moves", "nearest", with equal costs.
- Spreading processes: fire, infection, rotting oranges.
- Checking whether a graph is bipartite: colour the levels alternately and look for an edge within one colour.
- With different edge weights, use Dijkstra.

## Pitfalls

- Marking a vertex as visited when it leaves the queue instead of when it enters. The same vertex is then queued many times.
- `list.pop(0)` instead of `deque.popleft()`.
- Covering only one component. Loop over all vertices if the graph may be disconnected.
- Leaving part of the state out of the visited record, such as keys held or walls broken.

## Notes

In an undirected graph, every edge joins vertices whose BFS distances differ by at most 1. Exams use this to rule out impossible level assignments.
