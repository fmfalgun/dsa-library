---
slug: bellman-ford
kind: concept
title: Bellman-Ford algorithm
summary: Finds shortest paths from one source with negative weights allowed, and detects negative cycles, in O(VE).
type: algorithm
aliases: [bellman-ford shortest path]
complexity:
  worst: {time: "O(V * E)", space: "O(V)"}
  best: {time: "O(E)", space: "O(V)"}
prerequisites: [graph-representation, dynamic-programming]
related: [dijkstra]
tags: [graphs, shortest-paths, dynamic-programming]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

Dijkstra trusts that the closest vertex is final. With negative edges, a longer start can still turn out cheaper. Bellman-Ford trusts nothing: it checks every edge again and again until no improvement is possible.

## How it works

1. Set the source distance to 0 and all others to infinity.
2. Relax every edge. Repeat this V - 1 times.
3. Relax every edge once more. If anything still improves, a negative cycle can be reached from the source.

**Why V - 1 rounds.** A shortest path without cycles has at most V - 1 edges. After round i, every shortest path with at most i edges is correct. This is dynamic programming over the number of edges.

For A->B 4, A->C 5, C->B -3, B->D 2, relaxing the edges in this order:

| Round | A | B | C | D |
| --- | --- | --- | --- | --- |
| start | 0 | inf | inf | inf |
| 1 | 0 | 2 | 5 | 6 |
| 2 | 0 | 2 | 5 | 4 |
| 3 | 0 | 2 | 5 | 4 |

In round 1 the edge order was A->B, A->C, B->D, C->B, so D first got 4 + 2 = 6 before B improved to 2. Dijkstra would settle B at 4 before C at 5, and would be wrong unless it reopened B.

## Operations and complexity

| Case | Time |
| --- | --- |
| worst | O(V * E), which is O(V^3) on dense graphs |
| best, stopping when a round changes nothing | O(E) |

Space is O(V).

## Implementation

```python
"""Bellman-Ford with early exit and negative cycle detection."""

import math


def bellman_ford(vertices, edges, source):
    """Return {vertex: distance}; raise ValueError if source reaches a negative cycle.

    edges is a list of (start, end, weight).
    """
    distance = {vertex: math.inf for vertex in vertices}
    distance[source] = 0
    for _ in range(len(distance)):
        changed = False
        for start, end, weight in edges:
            if distance[start] + weight < distance[end]:
                distance[end] = distance[start] + weight
                changed = True
        if not changed:
            return distance
    raise ValueError("a negative cycle is reachable from the source")


edges = [("A", "B", 4), ("A", "C", 5), ("B", "D", 2), ("C", "B", -3)]
assert bellman_ford("ABCD", edges, "A") == {"A": 0, "B": 2, "C": 5, "D": 4}
assert bellman_ford("ABCDE", edges, "A")["E"] == math.inf
try:
    bellman_ford("ABCD", edges + [("D", "C", -2)], "A")
    raise AssertionError("the cycle C, B, D has weight -3")
except ValueError:
    pass
```

The loop runs V times. If round V still changes something, there is a negative cycle.

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>
#include <limits.h>
#include <stdbool.h>

typedef struct {
    int start, end, weight;
} Edge;

/* Fills distance from source (INT_MAX: unreachable); returns false on a negative cycle. */
bool bellman_ford(const Edge *edges, int edge_count, int source, int *distance, int vertex_count) {
    for (int vertex = 0; vertex < vertex_count; vertex++) distance[vertex] = INT_MAX;
    distance[source] = 0;
    for (int round = 0; round < vertex_count; round++) {
        bool changed = false;
        for (const Edge *edge = edges; edge < edges + edge_count; edge++) {
            if (distance[edge->start] == INT_MAX) continue; /* also prevents overflow */
            if (distance[edge->start] + edge->weight >= distance[edge->end]) continue;
            distance[edge->end] = distance[edge->start] + edge->weight;
            changed = true;
        }
        if (!changed) return true;
    }
    return false;
}

int main(void) {
    Edge edges[] = {{0, 1, 4}, {0, 2, 5}, {1, 3, 2}, {2, 1, -3}, {3, 2, -2}};
    int distance[5];
    assert(bellman_ford(edges, 4, 0, distance, 5)); /* without the last edge */
    assert(distance[1] == 2 && distance[2] == 5 && distance[3] == 4 && distance[4] == INT_MAX);
    assert(!bellman_ford(edges, 5, 0, distance, 5));
    return 0;
}
```

### C++

```cpp
#include <cassert>
#include <limits>
#include <optional>
#include <vector>

struct Edge {
    int start, end, weight;
};

constexpr int unreachable = std::numeric_limits<int>::max();

/// Returns the distances from source, or nothing if it reaches a negative cycle.
std::optional<std::vector<int>> bellman_ford(int vertex_count, const std::vector<Edge>& edges, int source) {
    std::vector<int> distance(vertex_count, unreachable);
    distance[source] = 0;
    for (int round = 0; round < vertex_count; ++round) {
        bool changed = false;
        for (auto [start, end, weight] : edges) {
            if (distance[start] == unreachable || distance[start] + weight >= distance[end]) continue;
            distance[end] = distance[start] + weight;
            changed = true;
        }
        if (!changed) return distance;
    }
    return std::nullopt;
}

int main() {
    std::vector<Edge> edges{{0, 1, 4}, {0, 2, 5}, {1, 3, 2}, {2, 1, -3}};
    assert((bellman_ford(5, edges, 0) == std::vector{0, 2, 5, 4, unreachable}));
    edges.push_back({3, 2, -2});
    assert(!bellman_ford(5, edges, 0));
}
```

### C# (.NET)

```csharp
using static Algorithms;

List<(int, int, int)> edges = [(0, 1, 4), (0, 2, 5), (1, 3, 2), (2, 1, -3)];
Check(BellmanFord(5, edges, 0)!.SequenceEqual([0, 2, 5, 4, null]));
edges.Add((3, 2, -2));
Check(BellmanFord(5, edges, 0) == null);

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}

static class Algorithms
{
    // Returns the distances from source (null: unreachable), or null if it reaches a negative cycle.
    public static int?[]? BellmanFord(int vertexCount, List<(int Start, int End, int Weight)> edges, int source)
    {
        var distance = new int?[vertexCount];
        distance[source] = 0;
        for (var round = 0; round < vertexCount; round++)
        {
            var changed = false;
            foreach (var (start, end, weight) in edges)
            {
                var candidate = distance[start] + weight; // null stays null
                if (candidate == null || candidate >= distance[end]) continue;
                distance[end] = candidate;
                changed = true;
            }
            if (!changed) return distance;
        }
        return null;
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

const unreachable = math.MaxInt

type edge struct{ start, end, weight int }

// bellmanFord returns the distances from source; ok is false if it reaches a negative cycle.
func bellmanFord(vertexCount int, edges []edge, source int) (distance []int, ok bool) {
	distance = make([]int, vertexCount)
	for vertex := range distance {
		distance[vertex] = unreachable
	}
	distance[source] = 0
	for range vertexCount {
		changed := false
		for _, e := range edges {
			if distance[e.start] != unreachable && distance[e.start]+e.weight < distance[e.end] {
				distance[e.end] = distance[e.start] + e.weight
				changed = true
			}
		}
		if !changed {
			return distance, true
		}
	}
	return nil, false
}

// check panics when a condition does not hold.
func check(condition bool) {
	if !condition {
		panic("check failed")
	}
}

func main() {
	edges := []edge{{0, 1, 4}, {0, 2, 5}, {1, 3, 2}, {2, 1, -3}}
	distance, ok := bellmanFord(5, edges, 0)
	check(ok && slices.Equal(distance, []int{0, 2, 5, 4, unreachable}))
	_, ok = bellmanFord(5, append(edges, edge{3, 2, -2}), 0)
	check(!ok)
}
```

### Java

```java
import java.util.*;

public class Main {
    record Edge(int start, int end, int weight) {}

    static final int UNREACHABLE = Integer.MAX_VALUE;

    /** Returns the distances from source; throws if it reaches a negative cycle. */
    static int[] bellmanFord(int vertexCount, List<Edge> edges, int source) {
        int[] distance = new int[vertexCount];
        Arrays.fill(distance, UNREACHABLE);
        distance[source] = 0;
        for (int round = 0; round < vertexCount; round++) {
            boolean changed = false;
            for (Edge edge : edges) {
                if (distance[edge.start()] == UNREACHABLE) continue; // also prevents overflow
                int candidate = distance[edge.start()] + edge.weight();
                if (candidate >= distance[edge.end()]) continue;
                distance[edge.end()] = candidate;
                changed = true;
            }
            if (!changed) return distance;
        }
        throw new IllegalArgumentException("a negative cycle is reachable");
    }

    /** Throws when a condition does not hold. */
    static void check(boolean condition) {
        if (!condition) throw new AssertionError("check failed");
    }

    public static void main(String[] args) {
        List<Edge> edges = new ArrayList<>(List.of(
                new Edge(0, 1, 4), new Edge(0, 2, 5), new Edge(1, 3, 2), new Edge(2, 1, -3)));
        check(Arrays.equals(bellmanFord(5, edges, 0), new int[] {0, 2, 5, 4, UNREACHABLE}));
        edges.add(new Edge(3, 2, -2));
        boolean cycleFound = false;
        try {
            bellmanFord(5, edges, 0);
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

/** Returns the distances from source, or null if it reaches a negative cycle. */
function bellmanFord(vertexCount, edges, source) {
  const distance = new Array(vertexCount).fill(Infinity);
  distance[source] = 0;
  for (let round = 0; round < vertexCount; round += 1) {
    let changed = false;
    for (const [start, end, weight] of edges) {
      if (distance[start] + weight >= distance[end]) continue; // Infinity stays Infinity
      distance[end] = distance[start] + weight;
      changed = true;
    }
    if (!changed) return distance;
  }
  return null;
}

const edges = [[0, 1, 4], [0, 2, 5], [1, 3, 2], [2, 1, -3]];
assert.deepEqual(bellmanFord(5, edges, 0), [0, 2, 5, 4, Infinity]);
assert.equal(bellmanFord(5, [...edges, [3, 2, -2]], 0), null);
```

### Rust

```rust
/// Returns the distances from source, or Err if it reaches a negative cycle.
/// Each edge is (start, end, weight); None means unreachable.
fn bellman_ford(count: usize, edges: &[(usize, usize, i32)], source: usize) -> Result<Vec<Option<i32>>, &'static str> {
    let mut distance = vec![None; count];
    distance[source] = Some(0);
    for _ in 0..count {
        let mut changed = false;
        for &(start, end, weight) in edges {
            let Some(reached) = distance[start] else { continue };
            if distance[end].is_none_or(|known| reached + weight < known) {
                distance[end] = Some(reached + weight);
                changed = true;
            }
        }
        if !changed {
            return Ok(distance);
        }
    }
    Err("a negative cycle is reachable")
}

fn main() {
    let edges = [(0, 1, 4), (0, 2, 5), (1, 3, 2), (2, 1, -3), (3, 2, -2)];
    assert_eq!(bellman_ford(5, &edges[..4], 0), Ok(vec![Some(0), Some(2), Some(5), Some(4), None]));
    assert!(bellman_ford(5, &edges, 0).is_err());
}
```

## Variants

- **SPFA**: keeps a queue of vertices whose distance changed. Often faster, but still O(V * E) at worst.
- **At most k edges**: run exactly k rounds, reading from a copy of the previous round's distances.
- **Finding the cycle**: store previous vertices, take a vertex changed in the last round, step back V times to be inside the cycle, then follow it round.
- **Distance-vector routing**: the distributed version, used by the RIP protocol.
- **Johnson's algorithm**: uses it once to remove negative weights, then runs Dijkstra from each vertex.

## When to use / signals in a problem

- Negative weights: refunds, energy gained, currency exchange.
- "Is there a profitable loop?" For exchange rates, use weights -log(rate). A negative cycle then means a profit.
- Systems of constraints x - y <= c: each is an edge, and a solution exists exactly when there is no negative cycle.
- "At most k stops".

## Pitfalls

- In languages without a true infinity, adding a negative weight to a large number makes unreachable vertices look reachable. Check for infinity first.
- Only cycles reachable from the source are found. To find any cycle, start with all distances at 0.
- For "at most k edges", updating in place can use several edges in one round.
- An undirected negative edge is already a negative cycle, because it can be crossed back and forth.

## Notes

The order of edges changes how fast it converges, but not the result. In the best order, one round is enough. Exams ask how many rounds are needed at worst: V - 1, plus one to detect a negative cycle.
