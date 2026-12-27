---
slug: dijkstra
kind: concept
title: Dijkstra's algorithm
summary: Finds shortest paths from one source when edge weights are not negative, always settling the closest vertex next.
type: algorithm
aliases: [dijkstra shortest path]
complexity:
  binary-heap: {time: "O((V + E) log V)", space: "O(V + E)"}
  array: {time: "O(V^2)", space: "O(V)"}
  fibonacci-heap: {time: "O(E + V log V)", space: "O(V)"}
prerequisites: [graph-representation, heap, greedy]
related: [breadth-first-search]
tags: [graphs, shortest-paths, greedy, heaps]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

Water flows from the source through pipes, where a pipe's length is the edge weight. The water reaches each place by the shortest way first. Dijkstra processes places in the order in which the water arrives.

## How it works

Keep the best known distance for each vertex: 0 for the source and infinity for the others.

1. Take the unsettled vertex with the smallest distance. It is now settled, so its distance is final.
2. **Relax** each outgoing edge: if `distance[u] + weight < distance[v]`, update `distance[v]`.
3. Repeat until nothing reachable is left.

For A->B 4, A->C 1, C->B 2, B->D 1, C->D 5, from A:

| Settled | A | B | C | D |
| --- | --- | --- | --- | --- |
| start | 0 | inf | inf | inf |
| A | 0 | 4 | 1 | inf |
| C (1) | 0 | 3 | 1 | 6 |
| B (3) | 0 | 3 | 1 | 4 |
| D (4) | 0 | 3 | 1 | 4 |

The shortest path to D is A, C, B, D with length 4.

**Why it is correct.** Let u be the unsettled vertex with the smallest distance. Any other path to u must leave the settled part through some unsettled vertex x, whose distance is at least as large. The rest of the path cannot be negative, so it cannot be shorter. This is exactly the step that negative edges break.

**Lazy deletion.** Python's `heapq` cannot change a key. So push a new entry on each improvement, and skip an entry when it is popped if a shorter distance is already known.

## Operations and complexity

| Priority queue | Time | Best for |
| --- | --- | --- |
| plain array | O(V^2 + E) = O(V^2) | dense graphs |
| binary heap | O((V + E) log V) | sparse graphs |
| Fibonacci heap | O(E + V log V) | theory |

With lazy deletion the heap can hold O(E) entries. Because log E <= 2 log V, the time bound does not change.

## Implementation

```python
"""Dijkstra's algorithm with a binary heap and path recovery."""

import heapq
import math


def dijkstra(neighbours, source):
    """Return ({vertex: distance}, {vertex: previous vertex}) from source.

    neighbours maps each vertex to a list of (target, weight), weight >= 0.
    """
    distance = {vertex: math.inf for vertex in neighbours}
    previous = {}
    distance[source] = 0
    waiting = [(0, source)]
    while waiting:
        reached, vertex = heapq.heappop(waiting)
        if reached > distance[vertex]:
            continue  # an outdated entry
        for target, weight in neighbours[vertex]:
            candidate = reached + weight
            if candidate < distance[target]:
                distance[target] = candidate
                previous[target] = vertex
                heapq.heappush(waiting, (candidate, target))
    return distance, previous


def path_to(previous, source, target):
    """Return the vertices from source to target, or None if target was not reached."""
    path = [target]
    while path[-1] != source:
        if path[-1] not in previous:
            return None
        path.append(previous[path[-1]])
    return path[::-1]


graph = {"A": [("B", 4), ("C", 1)], "B": [("D", 1)], "C": [("B", 2), ("D", 5)], "D": [], "E": []}
distance, previous = dijkstra(graph, "A")
assert distance == {"A": 0, "B": 3, "C": 1, "D": 4, "E": math.inf}
assert path_to(previous, "A", "D") == ["A", "C", "B", "D"]
assert path_to(previous, "A", "E") is None
```

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>
#include <limits.h>
#include <stdbool.h>

enum { VERTEX_COUNT = 5, NO_EDGE = -1 };

/* Fills distance from source in O(V^2), without a heap; INT_MAX means unreachable. */
void dijkstra(int weight[VERTEX_COUNT][VERTEX_COUNT], int source, int distance[VERTEX_COUNT]) {
    bool settled[VERTEX_COUNT] = {false};
    for (int vertex = 0; vertex < VERTEX_COUNT; vertex++) distance[vertex] = INT_MAX;
    distance[source] = 0;
    for (;;) {
        int closest = -1;
        for (int vertex = 0; vertex < VERTEX_COUNT; vertex++)
            if (!settled[vertex] && distance[vertex] != INT_MAX &&
                (closest < 0 || distance[vertex] < distance[closest])) closest = vertex;
        if (closest < 0) return;
        settled[closest] = true;
        for (int end = 0; end < VERTEX_COUNT; end++) {
            if (weight[closest][end] == NO_EDGE) continue;
            int candidate = distance[closest] + weight[closest][end];
            if (candidate < distance[end]) distance[end] = candidate;
        }
    }
}

int main(void) {
    int weight[VERTEX_COUNT][VERTEX_COUNT] = { /* A B C D E */
        {-1, 4, 1, -1, -1}, {-1, -1, -1, 1, -1}, {-1, 2, -1, 5, -1}, {-1, -1, -1, -1, -1}, {-1, -1, -1, -1, -1}};
    int distance[VERTEX_COUNT], expected[] = {0, 3, 1, 4, INT_MAX};
    dijkstra(weight, 0, distance);
    for (int vertex = 0; vertex < VERTEX_COUNT; vertex++) assert(distance[vertex] == expected[vertex]);
    return 0;
}
```

### C++

```cpp
#include <cassert>
#include <functional>
#include <limits>
#include <queue>
#include <utility>
#include <vector>

struct Edge {
    int end, weight;
};

constexpr int unreachable = std::numeric_limits<int>::max();

/// Returns the distance from source to every vertex; weights must not be negative.
std::vector<int> dijkstra(const std::vector<std::vector<Edge>>& graph, int source) {
    std::vector<int> distance(graph.size(), unreachable);
    using Entry = std::pair<int, int>;  // distance, vertex
    std::priority_queue<Entry, std::vector<Entry>, std::greater<>> waiting;
    distance[source] = 0;
    waiting.push({0, source});
    while (!waiting.empty()) {
        auto [reached, vertex] = waiting.top();
        waiting.pop();
        if (reached > distance[vertex]) continue;  // an outdated entry
        for (auto [end, weight] : graph[vertex]) {
            if (reached + weight >= distance[end]) continue;
            distance[end] = reached + weight;
            waiting.push({distance[end], end});
        }
    }
    return distance;
}

int main() {
    auto distance = dijkstra({{{1, 4}, {2, 1}}, {{3, 1}}, {{1, 2}, {3, 5}}, {}, {}}, 0);
    assert((distance == std::vector{0, 3, 1, 4, unreachable}));
}
```

### C# (.NET)

```csharp
using static Algorithms;

var distance = Dijkstra([[(1, 4), (2, 1)], [(3, 1)], [(1, 2), (3, 5)], [], []], 0);
Check(distance[1] == 3 && distance[2] == 1 && distance[3] == 4 && !distance.ContainsKey(4));

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}

static class Algorithms
{
    // Returns the distance from source to every reachable vertex; weights must not be negative.
    public static Dictionary<int, int> Dijkstra((int End, int Weight)[][] graph, int source)
    {
        var settled = new Dictionary<int, int>();
        var waiting = new PriorityQueue<int, int>([(source, 0)]);
        while (waiting.TryDequeue(out var vertex, out var reached))
        {
            if (!settled.TryAdd(vertex, reached)) continue; // an outdated entry
            foreach (var (end, weight) in graph[vertex])
                if (!settled.ContainsKey(end)) waiting.Enqueue(end, reached + weight);
        }
        return settled;
    }
}
```

### Go

```go
package main

import "container/heap"

type edge struct{ end, weight int }

type entry struct{ distance, vertex int }

// entryHeap implements heap.Interface, ordered by distance.
type entryHeap []entry

func (h entryHeap) Len() int                    { return len(h) }
func (h entryHeap) Less(first, second int) bool { return h[first].distance < h[second].distance }
func (h entryHeap) Swap(first, second int)      { h[first], h[second] = h[second], h[first] }
func (h *entryHeap) Push(item any)              { *h = append(*h, item.(entry)) }
func (h *entryHeap) Pop() any {
	last := (*h)[len(*h)-1]
	*h = (*h)[:len(*h)-1]
	return last
}

// dijkstra returns the distance from source to each reachable vertex; weights must not be negative.
func dijkstra(graph [][]edge, source int) map[int]int {
	settled := map[int]int{}
	waiting := &entryHeap{{0, source}}
	for waiting.Len() > 0 {
		nearest := heap.Pop(waiting).(entry)
		if _, done := settled[nearest.vertex]; done {
			continue // an outdated entry
		}
		settled[nearest.vertex] = nearest.distance
		for _, e := range graph[nearest.vertex] {
			heap.Push(waiting, entry{nearest.distance + e.weight, e.end})
		}
	}
	return settled
}

// check panics when a condition does not hold.
func check(condition bool) {
	if !condition {
		panic("check failed")
	}
}

func main() {
	distance := dijkstra([][]edge{{{1, 4}, {2, 1}}, {{3, 1}}, {{1, 2}, {3, 5}}, {}, {}}, 0)
	_, reached := distance[4]
	check(distance[1] == 3 && distance[2] == 1 && distance[3] == 4 && !reached)
}
```

### Java

```java
import java.util.*;

public class Main {
    record Edge(int end, int weight) {}

    private record Entry(int vertex, int distance) {}

    /** Returns the distance from source to every vertex; weights must not be negative. */
    static int[] dijkstra(List<List<Edge>> graph, int source) {
        int[] distance = new int[graph.size()];
        Arrays.fill(distance, Integer.MAX_VALUE);
        distance[source] = 0;
        PriorityQueue<Entry> waiting = new PriorityQueue<>(Comparator.comparingInt(Entry::distance));
        waiting.add(new Entry(source, 0));
        while (!waiting.isEmpty()) {
            Entry nearest = waiting.remove();
            if (nearest.distance() > distance[nearest.vertex()]) continue; // an outdated entry
            for (Edge edge : graph.get(nearest.vertex())) {
                int candidate = nearest.distance() + edge.weight();
                if (candidate >= distance[edge.end()]) continue;
                distance[edge.end()] = candidate;
                waiting.add(new Entry(edge.end(), candidate));
            }
        }
        return distance;
    }

    /** Throws when a condition does not hold. */
    static void check(boolean condition) {
        if (!condition) throw new AssertionError("check failed");
    }

    public static void main(String[] args) {
        List<List<Edge>> graph = List.of(
                List.of(new Edge(1, 4), new Edge(2, 1)), List.of(new Edge(3, 1)),
                List.of(new Edge(1, 2), new Edge(3, 5)), List.of(), List.of());
        check(Arrays.equals(dijkstra(graph, 0), new int[] {0, 3, 1, 4, Integer.MAX_VALUE}));
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';

/** Returns the distances from source in O(V^2 + E). With a heap (see heap) it is O((V + E) log V). */
function dijkstra(graph, source) {
  const distance = Object.fromEntries(Object.keys(graph).map((vertex) => [vertex, Infinity]));
  distance[source] = 0;
  const unsettled = new Set(Object.keys(graph));
  while (unsettled.size > 0) {
    const closest = [...unsettled].reduce((best, vertex) => (distance[vertex] < distance[best] ? vertex : best));
    if (distance[closest] === Infinity) break;
    unsettled.delete(closest);
    for (const [end, weight] of Object.entries(graph[closest])) {
      distance[end] = Math.min(distance[end], distance[closest] + weight);
    }
  }
  return distance;
}

const graph = { A: { B: 4, C: 1 }, B: { D: 1 }, C: { B: 2, D: 5 }, D: {}, E: {} };
assert.deepEqual(dijkstra(graph, 'A'), { A: 0, B: 3, C: 1, D: 4, E: Infinity });
```

### Rust

```rust
use std::cmp::Reverse;
use std::collections::BinaryHeap;

/// Returns the distance from source to every vertex, or None if unreachable.
/// graph[v] lists (end, weight); unsigned weights cannot be negative.
fn dijkstra(graph: &[Vec<(usize, u32)>], source: usize) -> Vec<Option<u32>> {
    let mut settled = vec![None; graph.len()];
    let mut waiting = BinaryHeap::from([Reverse((0, source))]);
    while let Some(Reverse((reached, vertex))) = waiting.pop() {
        if settled[vertex].is_some() {
            continue; // an outdated entry
        }
        settled[vertex] = Some(reached);
        for &(end, weight) in &graph[vertex] {
            if settled[end].is_none() {
                waiting.push(Reverse((reached + weight, end)));
            }
        }
    }
    settled
}

fn main() {
    let graph = [vec![(1, 4), (2, 1)], vec![(3, 1)], vec![(1, 2), (3, 5)], vec![], vec![]];
    assert_eq!(dijkstra(&graph, 0), [Some(0), Some(3), Some(1), Some(4), None]);
}
```

## Variants

- **Stop early**: end when the target is settled (popped), not when it is first seen.
- **A-star search**: adds an estimate of the remaining distance to the priority. Common for maps and games.
- **Bidirectional**: search from both ends.
- **0-1 BFS**: a deque replaces the heap when weights are only 0 or 1.
- **Other costs**: works whenever extending a path never improves it, such as the widest path or the smallest maximum edge.
- **All sources**: run it V times on sparse graphs, or use Floyd-Warshall on dense ones.

## When to use / signals in a problem

- "Cheapest", "fastest" or "shortest" with weights that are not negative.
- Road maps, network routing (OSPF uses it), minimum effort paths.
- Equal weights: BFS is simpler. Negative weights: Bellman-Ford. DAG: topological order.

## Pitfalls

- Negative edges give wrong answers without any warning, even with no negative cycle.
- Adding a constant to all weights to remove negatives does not work, because it punishes paths with more edges.
- Forgetting to skip outdated heap entries, which can make it much slower.
- Putting (vertex, distance) in the heap instead of (distance, vertex).
- Stopping when the target is first added to the heap.

## Notes

The previous-vertex links form a shortest path tree. It is not necessarily a minimum spanning tree: the first minimises each distance from the source, and the second minimises the total weight. If all weights are multiplied by a positive constant, the shortest paths stay the same. If a constant is added, they may change.
