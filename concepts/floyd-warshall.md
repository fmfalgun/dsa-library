---
slug: floyd-warshall
kind: concept
title: Floyd-Warshall algorithm
summary: Finds shortest paths between all pairs of vertices with three nested loops in O(V^3), allowing negative edges.
type: algorithm
aliases: [all-pairs shortest paths]
complexity:
  all-pairs: {time: "O(V^3)", space: "O(V^2)"}
prerequisites: [graph-representation, dynamic-programming]
related: [dijkstra, bellman-ford]
tags: [graphs, shortest-paths, dynamic-programming, matrices]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

Start with direct roads only. Then open one city at a time as a place to change. Each time, ask for every pair: is going through this new city shorter? When all cities are open, all distances are final.

## How it works

Let `d[i][j]` be the best distance from i to j using only the first k vertices as stops in between. When vertex k opens, a path either ignores it or passes through it once:

```text
d[i][j] = min(d[i][j], d[i][k] + d[k][j])
```

Begin with edge weights, 0 on the diagonal and infinity where there is no edge.

For edges 0->1 3, 0->2 8, 1->2 2, 2->0 5:

| Stop opened | Improvement |
| --- | --- |
| 0 | 2->1 becomes 5 + 3 = 8 |
| 1 | 0->2 becomes 3 + 2 = 5 |
| 2 | 1->0 becomes 2 + 5 = 7 |

**Why one matrix is enough.** In round k, `d[i][k]` and `d[k][j]` cannot change, because `d[k][k]` is 0 when there are no negative cycles. So updating in place is safe.

## Operations and complexity

| Method for all pairs | Time |
| --- | --- |
| Floyd-Warshall | O(V^3) |
| Dijkstra from each vertex, binary heap | O(V (V + E) log V), no negative edges |
| Johnson | O(V E log V), negative edges allowed |
| Bellman-Ford from each vertex | O(V^2 E) |

Space is O(V^2). It is practical up to about V = 500 in a compiled language.

## Implementation

```python
"""Floyd-Warshall with path recovery and negative cycle detection."""

import math


def floyd_warshall(count, edges):
    """Return (distance, following) matrices for vertices 0 .. count - 1.

    following[i][j] is the vertex after i on a shortest path to j, or None.
    Raise ValueError if the graph has a negative cycle.
    """
    distance = [[0 if row == column else math.inf for column in range(count)] for row in range(count)]
    following = [[None] * count for _ in range(count)]
    for start, end, weight in edges:
        if weight < distance[start][end]:
            distance[start][end] = weight
            following[start][end] = end
    for stop in range(count):
        open_stop(distance, following, stop)
    if any(distance[vertex][vertex] < 0 for vertex in range(count)):
        raise ValueError("the graph has a negative cycle")
    return distance, following


def open_stop(distance, following, stop):
    """Improve every pair that becomes shorter by passing through stop."""
    for start, row in enumerate(distance):
        for end, onward in enumerate(distance[stop]):
            if row[stop] + onward < row[end]:
                row[end] = row[stop] + onward
                following[start][end] = following[start][stop]


def path_between(following, start, end):
    """Return the vertices of a shortest path, or None if there is no path."""
    if start != end and following[start][end] is None:
        return None
    path = [start]
    while path[-1] != end:
        path.append(following[path[-1]][end])
    return path


distance, following = floyd_warshall(4, [(0, 1, 3), (0, 2, 8), (1, 2, 2), (2, 0, 5)])
assert [row[:3] for row in distance[:3]] == [[0, 3, 5], [7, 0, 2], [5, 8, 0]]
assert path_between(following, 0, 2) == [0, 1, 2]
assert path_between(following, 0, 3) is None
```

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>

enum { VERTEX_COUNT = 4, FAR = 1000000000 }; /* FAR + FAR still fits in an int */

/* Turns a matrix of edge weights into a matrix of shortest distances. */
void floyd_warshall(int distance[VERTEX_COUNT][VERTEX_COUNT]) {
    for (int stop = 0; stop < VERTEX_COUNT; stop++)
        for (int start = 0; start < VERTEX_COUNT; start++)
            for (int end = 0; end < VERTEX_COUNT; end++) {
                if (distance[start][stop] == FAR || distance[stop][end] == FAR) continue;
                int through = distance[start][stop] + distance[stop][end];
                if (through < distance[start][end]) distance[start][end] = through;
            }
}

int main(void) {
    int distance[VERTEX_COUNT][VERTEX_COUNT] = {
        {0, 3, 8, FAR}, {FAR, 0, 2, FAR}, {5, FAR, 0, FAR}, {FAR, FAR, FAR, 0}};
    floyd_warshall(distance);
    assert(distance[0][2] == 5 && distance[1][0] == 7 && distance[2][1] == 8);
    assert(distance[0][3] == FAR);
    return 0;
}
```

### C++

```cpp
#include <algorithm>
#include <cassert>
#include <vector>

constexpr long long far = 1'000'000'000'000'000;  // far + far still fits

using Matrix = std::vector<std::vector<long long>>;

/// Returns the shortest distances for a matrix of edge weights (far: no edge).
Matrix floyd_warshall(Matrix distance) {
    for (std::size_t stop = 0; stop < distance.size(); ++stop)
        for (auto& row : distance)
            for (std::size_t end = 0; end < row.size(); ++end)
                if (row[stop] < far && distance[stop][end] < far)
                    row[end] = std::min(row[end], row[stop] + distance[stop][end]);
    return distance;
}

int main() {
    auto distance = floyd_warshall({{0, 3, 8, far}, {far, 0, 2, far}, {5, far, 0, far}, {far, far, far, 0}});
    assert((distance == Matrix{{0, 3, 5, far}, {7, 0, 2, far}, {5, 8, 0, far}, {far, far, far, 0}}));
}
```

### C# (.NET)

```csharp
using static Algorithms;

const double far = double.PositiveInfinity;
double[,] distance = { { 0, 3, 8, far }, { far, 0, 2, far }, { 5, far, 0, far }, { far, far, far, 0 } };
FloydWarshall(distance);
Check(distance[0, 2] == 5 && distance[1, 0] == 7 && distance[2, 1] == 8 && distance[0, 3] == far);

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}

static class Algorithms
{
    // Turns a matrix of edge weights into shortest distances. Infinity means no edge.
    public static void FloydWarshall(double[,] distance)
    {
        var count = distance.GetLength(0);
        for (var stop = 0; stop < count; stop++)
            for (var start = 0; start < count; start++)
                for (var end = 0; end < count; end++)
                    distance[start, end] = Math.Min(distance[start, end], distance[start, stop] + distance[stop, end]);
    }
}
```

### Go

```go
package main

import "math"

const far = math.MaxInt / 2 // far + far still fits

// floydWarshall turns a matrix of edge weights into shortest distances.
func floydWarshall(distance [][]int) {
	for stop := range distance {
		for _, row := range distance {
			for end := range row {
				if row[stop] < far && distance[stop][end] < far {
					row[end] = min(row[end], row[stop]+distance[stop][end])
				}
			}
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
	distance := [][]int{{0, 3, 8, far}, {far, 0, 2, far}, {5, far, 0, far}, {far, far, far, 0}}
	floydWarshall(distance)
	check(distance[0][2] == 5 && distance[1][0] == 7 && distance[2][1] == 8 && distance[0][3] == far)
}
```

### Java

```java
public class Main {
    static final int FAR = 1_000_000_000; // FAR + FAR still fits in an int

    /** Turns a matrix of edge weights into shortest distances. */
    static void floydWarshall(int[][] distance) {
        for (int stop = 0; stop < distance.length; stop++) {
            for (int[] row : distance) {
                for (int end = 0; end < row.length; end++) {
                    if (row[stop] == FAR || distance[stop][end] == FAR) continue;
                    row[end] = Math.min(row[end], row[stop] + distance[stop][end]);
                }
            }
        }
    }

    /** Throws when a condition does not hold. */
    static void check(boolean condition) {
        if (!condition) throw new AssertionError("check failed");
    }

    public static void main(String[] args) {
        int[][] distance = {{0, 3, 8, FAR}, {FAR, 0, 2, FAR}, {5, FAR, 0, FAR}, {FAR, FAR, FAR, 0}};
        floydWarshall(distance);
        check(distance[0][2] == 5 && distance[1][0] == 7 && distance[2][1] == 8 && distance[0][3] == FAR);
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';

/** Returns the shortest distances for a matrix of edge weights (Infinity: no edge). */
function floydWarshall(weights) {
  const distance = weights.map((row) => [...row]);
  for (const stop of distance.keys()) {
    for (const row of distance) {
      for (const end of row.keys()) row[end] = Math.min(row[end], row[stop] + distance[stop][end]);
    }
  }
  return distance;
}

const far = Infinity;
const distance = floydWarshall([[0, 3, 8, far], [far, 0, 2, far], [5, far, 0, far], [far, far, far, 0]]);
assert.deepEqual(distance, [[0, 3, 5, far], [7, 0, 2, far], [5, 8, 0, far], [far, far, far, 0]]);
```

### Rust

```rust
/// Turns a matrix of edge weights into shortest distances. None means no path.
fn floyd_warshall(distance: &mut [Vec<Option<i32>>]) {
    let count = distance.len();
    for stop in 0..count {
        for start in 0..count {
            for end in 0..count {
                if let (Some(first), Some(second)) = (distance[start][stop], distance[stop][end]) {
                    let through = first + second;
                    if distance[start][end].is_none_or(|known| through < known) {
                        distance[start][end] = Some(through);
                    }
                }
            }
        }
    }
}

fn main() {
    let mut distance = vec![
        vec![Some(0), Some(3), Some(8), None],
        vec![None, Some(0), Some(2), None],
        vec![Some(5), None, Some(0), None],
        vec![None, None, None, Some(0)],
    ];
    floyd_warshall(&mut distance);
    assert_eq!(distance[0], [Some(0), Some(3), Some(5), None]);
    assert_eq!((distance[1][0], distance[2][1]), (Some(7), Some(8)));
}
```

## Variants

- **Transitive closure (Warshall)**: store true or false, with `reach[i][j] or (reach[i][k] and reach[k][j])`. Bit sets make it much faster.
- **Widest path**: use max and min instead of min and plus.
- **Adding vertices one at a time**: the outer loop can follow any order, which answers questions such as "distances after each city opens".
- **Shortest cycle**: the smallest `d[i][i]`, if the diagonal starts at infinity.

## When to use / signals in a problem

- Distances between all pairs, with small V (up to about 400 or 500).
- Dense graphs, or negative edges without negative cycles.
- Many distance queries on a graph that does not change.

## Pitfalls

- The stop must be the **outermost** loop. Any other order can give wrong answers.
- Overflow when adding two "infinite" values in fixed-size integers. Use a limit such as 10^9 with 64-bit sums, or check first.
- Forgetting zeros on the diagonal.
- Overwriting with the last of several parallel edges. Keep the smallest.

## Notes

Exams often show the matrix and ask for it after opening one vertex. In round k, row k and column k stay the same, and each other cell needs one comparison.
