---
slug: bridges-and-articulation-points
kind: concept
title: Bridges and articulation points
summary: Finds the edges and vertices whose removal disconnects an undirected graph, with a single depth-first search.
type: algorithm
aliases: [cut edges, cut vertices, critical connections]
complexity:
  find-all: {time: "O(V + E)", space: "O(V)"}
prerequisites: [depth-first-search]
related: [strongly-connected-components]
tags: [graphs]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

Some roads are the only link between two parts of a country. If one closes, the parts are cut off. Such a road is a **bridge**. A town that all traffic must pass through is an **articulation point**. In a network, these are the single points of failure.

## How it works

Run a DFS and give each vertex two numbers:

- `entry`: when it was first visited.
- `low`: the smallest entry number that can be reached from its subtree using at most one back edge.

For a vertex v:

- edge to a new vertex c: search c, then `low[v] = min(low[v], low[c])`
- edge to a visited vertex w, other than the edge to the parent: `low[v] = min(low[v], entry[w])`

**The rules**, for a tree edge v - c where c is the child:

| Found | Condition | Meaning |
| --- | --- | --- |
| bridge v - c | low[c] > entry[v] | c's subtree cannot reach v or higher any other way |
| articulation point v, not the root | low[c] >= entry[v] for some child c | c's subtree cannot get past v |
| articulation point v, the root | two or more tree children | the children are connected only through the root |

For edges 0-1, 1-2, 2-0, 1-3, 3-4, from 0:

| Vertex | entry | low |
| --- | --- | --- |
| 0 | 0 | 0 |
| 1 | 1 | 0 |
| 2 | 2 | 0 |
| 3 | 3 | 3 |
| 4 | 4 | 4 |

Bridges: 1-3 because 3 > 1, and 3-4 because 4 > 3. Articulation points: 1 and 3. The triangle 0-1-2 has no bridge, because each edge has a way round.

## Operations and complexity

One DFS: O(V + E) time and O(V) extra space. Removing each edge in turn and testing connectivity would take O(E (V + E)).

## Implementation

```python
"""Bridges and articulation points of a simple undirected graph."""


def find_critical(neighbours):
    """Return (bridges, articulation points) as sets; a bridge is (parent, child)."""
    entry, low = {}, {}
    bridges, points = set(), set()

    def search(vertex, parent):
        """Number the subtree of vertex and record what is critical in it."""
        entry[vertex] = low[vertex] = len(entry)
        child_count = 0
        for neighbour in neighbours[vertex]:
            if neighbour == parent:
                continue
            if neighbour in entry:
                low[vertex] = min(low[vertex], entry[neighbour])
                continue
            child_count += 1
            search(neighbour, vertex)
            low[vertex] = min(low[vertex], low[neighbour])
            if low[neighbour] > entry[vertex]:
                bridges.add((vertex, neighbour))
            if parent is not None and low[neighbour] >= entry[vertex]:
                points.add(vertex)
        if parent is None and child_count > 1:
            points.add(vertex)

    for start in neighbours:
        if start not in entry:
            search(start, None)
    return bridges, points


graph = {0: [1, 2], 1: [0, 2, 3], 2: [0, 1], 3: [1, 4], 4: [3]}
assert find_critical(graph) == ({(1, 3), (3, 4)}, {1, 3})
two_triangles = {0: [1, 2, 3, 4], 1: [0, 2], 2: [0, 1], 3: [0, 4], 4: [0, 3]}
assert find_critical(two_triangles) == (set(), {0})  # a cut vertex without any bridge
```

It is recursive, so very long paths need a higher recursion limit or an explicit stack.

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>
#include <stdbool.h>

enum { VERTEX_COUNT = 5 };

typedef struct {
    bool joined[VERTEX_COUNT][VERTEX_COUNT];
    int entered[VERTEX_COUNT], lowest[VERTEX_COUNT], clock; /* entered: 0 while unvisited */
    bool cut_vertex[VERTEX_COUNT];
    int bridges;
} Search;

/* Visits vertex and records the bridges and cut vertices below it; the root has parent -1. */
void visit(Search *search, int vertex, int parent) {
    int children = 0;
    search->entered[vertex] = search->lowest[vertex] = ++search->clock;
    for (int next = 0; next < VERTEX_COUNT; next++) {
        if (!search->joined[vertex][next] || next == parent) continue;
        int reached = search->entered[next];
        if (reached == 0) {
            children++;
            visit(search, next, vertex);
            reached = search->lowest[next];
            if (reached > search->entered[vertex]) search->bridges++; /* no other way back */
            if (parent >= 0 && reached >= search->entered[vertex]) search->cut_vertex[vertex] = true;
        }
        if (reached < search->lowest[vertex]) search->lowest[vertex] = reached;
    }
    if (parent < 0 && children > 1) search->cut_vertex[vertex] = true;
}

int main(void) {
    int edges[][2] = {{0, 1}, {1, 2}, {2, 0}, {1, 3}, {3, 4}};
    Search search = {0};
    for (int index = 0; index < 5; index++)
        search.joined[edges[index][0]][edges[index][1]] = search.joined[edges[index][1]][edges[index][0]] = true;
    visit(&search, 0, -1);
    assert(search.bridges == 2);
    assert(!search.cut_vertex[0] && search.cut_vertex[1] && !search.cut_vertex[2]);
    assert(search.cut_vertex[3] && !search.cut_vertex[4]);
    return 0;
}
```

### C++

```cpp
#include <algorithm>
#include <cassert>
#include <set>
#include <utility>
#include <vector>

/// Finds the critical edges and vertices of a simple undirected graph.
class CriticalFinder {
public:
    explicit CriticalFinder(const std::vector<std::vector<int>>& graph)
        : graph_(graph), entered_(graph.size()), lowest_(graph.size()) {
        for (std::size_t vertex = 0; vertex < graph.size(); ++vertex)
            if (entered_[vertex] == 0) visit(static_cast<int>(vertex), -1);
    }

    std::set<std::pair<int, int>> bridges;
    std::set<int> cut_vertices;

private:
    /// Visits vertex; lowest_ becomes the earliest vertex reachable without the parent edge.
    void visit(int vertex, int parent) {
        int children = 0;
        entered_[vertex] = lowest_[vertex] = ++clock_;
        for (int next : graph_[vertex]) {
            if (next == parent) continue;
            if (entered_[next] != 0) {
                lowest_[vertex] = std::min(lowest_[vertex], entered_[next]);
                continue;
            }
            ++children;
            visit(next, vertex);
            lowest_[vertex] = std::min(lowest_[vertex], lowest_[next]);
            if (lowest_[next] > entered_[vertex]) bridges.insert(std::minmax(vertex, next));
            if (parent >= 0 && lowest_[next] >= entered_[vertex]) cut_vertices.insert(vertex);
        }
        if (parent < 0 && children > 1) cut_vertices.insert(vertex);
    }

    const std::vector<std::vector<int>>& graph_;
    std::vector<int> entered_, lowest_;
    int clock_ = 0;
};

int main() {
    const std::vector<std::vector<int>> graph{{1, 2}, {0, 2, 3}, {1, 0}, {1, 4}, {3}};
    const CriticalFinder finder(graph);
    assert((finder.bridges == std::set<std::pair<int, int>>{{1, 3}, {3, 4}}));
    assert((finder.cut_vertices == std::set<int>{1, 3}));
}
```

### C# (.NET)

```csharp
using static Algorithms;

var (bridges, cutVertices) = FindCritical([[1, 2], [0, 2, 3], [1, 0], [1, 4], [3]]);
Check(bridges.Order().SequenceEqual([(1, 3), (3, 4)]));
Check(cutVertices.SequenceEqual([1, 3]));

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}

static class Algorithms
{
    // Returns the critical edges and vertices of a simple undirected graph.
    public static (List<(int, int)> Bridges, SortedSet<int> CutVertices) FindCritical(int[][] graph)
    {
        var bridges = new List<(int, int)>();
        var cutVertices = new SortedSet<int>();
        var entered = new int[graph.Length]; // 0 while unvisited
        var clock = 0;

        // Visits vertex; returns the earliest vertex reachable without the parent edge.
        int Visit(int vertex, int parent)
        {
            int lowest = entered[vertex] = ++clock, children = 0;
            foreach (var next in graph[vertex].Where(next => next != parent))
            {
                if (entered[next] != 0)
                {
                    lowest = Math.Min(lowest, entered[next]);
                    continue;
                }
                children++;
                var reached = Visit(next, vertex);
                lowest = Math.Min(lowest, reached);
                if (reached > entered[vertex]) bridges.Add((vertex, next));
                if (parent >= 0 && reached >= entered[vertex]) cutVertices.Add(vertex);
            }
            if (parent < 0 && children > 1) cutVertices.Add(vertex);
            return lowest;
        }

        for (var vertex = 0; vertex < graph.Length; vertex++)
            if (entered[vertex] == 0) Visit(vertex, -1);
        return (bridges, cutVertices);
    }
}
```

### Go

```go
package main

import "slices"

type search struct {
	graph       [][]int
	entered     []int // 0 while unvisited
	clock       int
	bridges     [][2]int
	cutVertices map[int]bool
}

// visit returns the earliest vertex reachable from vertex without the parent edge.
func (s *search) visit(vertex, parent int) int {
	s.clock++
	s.entered[vertex] = s.clock
	lowest, children := s.clock, 0
	for _, next := range s.graph[vertex] {
		if next == parent {
			continue
		}
		if s.entered[next] != 0 {
			lowest = min(lowest, s.entered[next])
			continue
		}
		children++
		reached := s.visit(next, vertex)
		lowest = min(lowest, reached)
		if reached > s.entered[vertex] {
			s.bridges = append(s.bridges, [2]int{vertex, next})
		}
		if parent >= 0 && reached >= s.entered[vertex] {
			s.cutVertices[vertex] = true
		}
	}
	if parent < 0 && children > 1 {
		s.cutVertices[vertex] = true
	}
	return lowest
}

// findCritical searches every part of a simple undirected graph.
func findCritical(graph [][]int) *search {
	s := &search{graph: graph, entered: make([]int, len(graph)), cutVertices: map[int]bool{}}
	for vertex := range graph {
		if s.entered[vertex] == 0 {
			s.visit(vertex, -1)
		}
	}
	return s
}

// check panics when a condition does not hold.
func check(condition bool) {
	if !condition {
		panic("check failed")
	}
}

func main() {
	found := findCritical([][]int{{1, 2}, {0, 2, 3}, {1, 0}, {1, 4}, {3}})
	check(slices.Equal(found.bridges, [][2]int{{3, 4}, {1, 3}}))
	check(len(found.cutVertices) == 2 && found.cutVertices[1] && found.cutVertices[3])
}
```

### Java

```java
import java.util.*;

public class Main {
    private final int[][] graph;
    private final int[] entered; // 0 while unvisited
    private int clock = 0;
    private final Set<List<Integer>> bridges = new HashSet<>();
    private final Set<Integer> cutVertices = new HashSet<>();

    /** Searches every part of a simple undirected graph. */
    Main(int[][] graph) {
        this.graph = graph;
        entered = new int[graph.length];
        for (int vertex = 0; vertex < graph.length; vertex++) {
            if (entered[vertex] == 0) visit(vertex, -1);
        }
    }

    /** Returns the earliest vertex reachable from vertex without the parent edge. */
    private int visit(int vertex, int parent) {
        entered[vertex] = ++clock;
        int lowest = clock;
        int children = 0;
        for (int next : graph[vertex]) {
            if (next == parent) continue;
            if (entered[next] != 0) {
                lowest = Math.min(lowest, entered[next]);
                continue;
            }
            children++;
            int reached = visit(next, vertex);
            lowest = Math.min(lowest, reached);
            if (reached > entered[vertex]) bridges.add(List.of(vertex, next));
            if (parent >= 0 && reached >= entered[vertex]) cutVertices.add(vertex);
        }
        if (parent < 0 && children > 1) cutVertices.add(vertex);
        return lowest;
    }

    /** Throws when a condition does not hold. */
    static void check(boolean condition) {
        if (!condition) throw new AssertionError("check failed");
    }

    public static void main(String[] args) {
        Main found = new Main(new int[][] {{1, 2}, {0, 2, 3}, {1, 0}, {1, 4}, {3}});
        check(found.bridges.equals(Set.of(List.of(1, 3), List.of(3, 4))));
        check(found.cutVertices.equals(Set.of(1, 3)));
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';

/** Returns the critical edges and vertices of a simple undirected graph. */
function findCritical(graph) {
  const entered = new Map();
  const bridges = [];
  const cutVertices = new Set();

  /** Returns the earliest vertex reachable from vertex without the parent edge. */
  function visit(vertex, parent) {
    const time = entered.size;
    entered.set(vertex, time);
    let lowest = time;
    let children = 0;
    for (const next of graph[vertex]) {
      if (next === parent) continue;
      if (entered.has(next)) {
        lowest = Math.min(lowest, entered.get(next));
        continue;
      }
      children += 1;
      const reached = visit(next, vertex);
      lowest = Math.min(lowest, reached);
      if (reached > time) bridges.push([vertex, next]);
      if (parent !== null && reached >= time) cutVertices.add(vertex);
    }
    if (parent === null && children > 1) cutVertices.add(vertex);
    return lowest;
  }

  for (const vertex of graph.keys()) {
    if (!entered.has(vertex)) visit(vertex, null);
  }
  return { bridges, cutVertices };
}

const { bridges, cutVertices } = findCritical([[1, 2], [0, 2, 3], [1, 0], [1, 4], [3]]);
assert.deepEqual(bridges.toSorted(), [[1, 3], [3, 4]]);
assert.deepEqual(cutVertices, new Set([1, 3]));
```

### Rust

```rust
use std::collections::HashSet;

struct Search<'a> {
    graph: &'a [Vec<usize>],
    entered: Vec<Option<usize>>,
    clock: usize,
    bridges: Vec<(usize, usize)>,
    cut_vertices: HashSet<usize>,
}

impl Search<'_> {
    /// Returns the earliest vertex reachable from vertex without the parent edge.
    fn visit(&mut self, vertex: usize, parent: Option<usize>) -> usize {
        let time = self.clock;
        self.clock += 1;
        self.entered[vertex] = Some(time);
        let (mut lowest, mut children) = (time, 0);
        let graph = self.graph; // a copy of the reference, so self stays free for changes
        for &next in graph[vertex].iter().filter(|&&next| Some(next) != parent) {
            if let Some(earlier) = self.entered[next] {
                lowest = lowest.min(earlier);
                continue;
            }
            children += 1;
            let reached = self.visit(next, Some(vertex));
            lowest = lowest.min(reached);
            if reached > time {
                self.bridges.push((vertex, next));
            }
            if parent.is_some() && reached >= time {
                self.cut_vertices.insert(vertex);
            }
        }
        if parent.is_none() && children > 1 {
            self.cut_vertices.insert(vertex);
        }
        lowest
    }
}

/// Searches every part of a simple undirected graph.
fn find_critical(graph: &[Vec<usize>]) -> (Vec<(usize, usize)>, HashSet<usize>) {
    let entered = vec![None; graph.len()];
    let mut search = Search { graph, entered, clock: 0, bridges: Vec::new(), cut_vertices: HashSet::new() };
    for vertex in 0..graph.len() {
        if search.entered[vertex].is_none() {
            search.visit(vertex, None);
        }
    }
    (search.bridges, search.cut_vertices)
}

fn main() {
    let graph = [vec![1, 2], vec![0, 2, 3], vec![1, 0], vec![1, 4], vec![3]];
    let (bridges, cut_vertices) = find_critical(&graph);
    assert_eq!(bridges, [(3, 4), (1, 3)]);
    assert_eq!(cut_vertices, HashSet::from([1, 3]));
}
```

## Variants

- **2-edge-connected components**: remove all bridges, and the remaining pieces survive the loss of any one edge.
- **Biconnected components**: groups that survive the loss of any one vertex. Found with a stack of edges.
- **Bridge tree**: shrink each 2-edge-connected component to a vertex. The bridges then form a tree.

## When to use / signals in a problem

- "Critical connection", "single point of failure", reliability of networks.
- "Can every road be made one-way with everything still reachable?" Possible exactly when the graph is connected and has no bridges.

## Pitfalls

- Parallel edges: skipping the parent by vertex also skips a second edge to it. Skip by edge number instead.
- Using `>=` for bridges or `>` for articulation points.
- Forgetting the special rule for the root.
- Using `low[neighbour]` instead of `entry[neighbour]` for back edges, which gives wrong articulation points.

## Notes

The ends of a bridge are articulation points unless they have degree 1. An articulation point does not need to touch a bridge, as the two triangles sharing a vertex show.
