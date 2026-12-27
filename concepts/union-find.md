---
slug: union-find
kind: concept
title: Union-find
summary: Keeps items in disjoint groups and answers "are these two connected?" in almost constant time while groups merge.
type: data-structure
aliases: [disjoint set union, dsu, disjoint-set forest]
complexity:
  find: {time: "O(alpha(n)) amortized", space: "O(1)"}
  union: {time: "O(alpha(n)) amortized", space: "O(1)"}
  build: {time: "O(n)", space: "O(n)"}
prerequisites: [arrays, amortized-analysis]
related: [graph-representation]
tags: [union-find, graphs]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

Each group of friends chooses one representative. To check whether two people are in the same group, ask for their representatives and compare. When two groups merge, one representative starts reporting to the other.

## How it works

Every item stores a parent. A root is its own parent and represents its group.

- `find(x)`: follow parents up to the root.
- `union(a, b)`: find both roots, and if they differ, make one the parent of the other.

Without care the trees can become long chains, and `find` becomes O(n). Two improvements fix this:

1. **Union by size (or rank)**: attach the smaller tree under the larger. An item only gets deeper when its tree at least doubles, so the depth is at most log2(n).
2. **Path compression**: after finding the root, point the visited items closer to it.

Trace with items 0 to 4:

| Operation | Groups | Parents of 0 1 2 3 4 |
| --- | --- | --- |
| start | {0} {1} {2} {3} {4} | 0 1 2 3 4 |
| union(0, 1) | {0, 1} {2} {3} {4} | 0 0 2 3 4 |
| union(2, 3) | {0, 1} {2, 3} {4} | 0 0 2 2 4 |
| union(1, 3) | {0, 1, 2, 3} {4} | 0 0 0 2 4 |

## Operations and complexity

| Version | Worst single find | Amortized |
| --- | --- | --- |
| no improvement | O(n) | O(n) |
| union by size only | O(log n) | O(log n) |
| path compression only | O(n) | O(log n) |
| both | O(log n) | O(alpha(n)) |

alpha is the inverse Ackermann function. It is at most 4 for any n that could ever be stored, so treat it as a constant, although it is not exactly O(1).

## Implementation

```python
"""Union-find with union by size and path halving."""


class UnionFind:
    """Disjoint groups over the items 0 .. count - 1."""

    def __init__(self, count):
        """Put every item in its own group."""
        self._parent = list(range(count))
        self._size = [1] * count
        self.group_count = count

    def find(self, item):
        """Return the representative of the item's group, shortening the path."""
        while self._parent[item] != item:
            self._parent[item] = self._parent[self._parent[item]]
            item = self._parent[item]
        return item

    def union(self, first, second):
        """Merge the two groups; return False if they were already one group."""
        large, small = self.find(first), self.find(second)
        if large == small:
            return False
        if self._size[large] < self._size[small]:
            large, small = small, large
        self._parent[small] = large
        self._size[large] += self._size[small]
        self.group_count -= 1
        return True

    def connected(self, first, second):
        """Return whether both items are in the same group."""
        return self.find(first) == self.find(second)


groups = UnionFind(5)
assert groups.union(0, 1) and groups.union(2, 3)
assert not groups.connected(0, 3)
assert groups.union(1, 3)
assert groups.connected(0, 2) and not groups.connected(0, 4)
assert not groups.union(0, 3)  # already connected: this edge would close a cycle
assert groups.group_count == 2
```

Path halving, used here, points every second item on the path to its grandparent. It has the same bound as full compression and needs no recursion.

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>
#include <stdbool.h>

enum { ITEM_COUNT = 5 };

typedef struct {
    int parent[ITEM_COUNT], size[ITEM_COUNT];
} UnionFind;

/* Puts every item in its own group. */
void init_groups(UnionFind *groups) {
    for (int item = 0; item < ITEM_COUNT; item++) {
        groups->parent[item] = item;
        groups->size[item] = 1;
    }
}

/* Returns the representative of item's group, shortening the path. */
int find(UnionFind *groups, int item) {
    while (groups->parent[item] != item) item = groups->parent[item] = groups->parent[groups->parent[item]];
    return item;
}

/* Merges two groups; returns false if they were already one. */
bool unite(UnionFind *groups, int first, int second) {
    int large = find(groups, first), small = find(groups, second);
    if (large == small) return false;
    if (groups->size[large] < groups->size[small]) {
        int saved = large;
        large = small;
        small = saved;
    }
    groups->parent[small] = large;
    groups->size[large] += groups->size[small];
    return true;
}

int main(void) {
    UnionFind groups;
    init_groups(&groups);
    assert(unite(&groups, 0, 1) && unite(&groups, 2, 3) && find(&groups, 0) != find(&groups, 3));
    assert(unite(&groups, 1, 3) && !unite(&groups, 0, 2));
    assert(find(&groups, 0) == find(&groups, 2) && find(&groups, 0) != find(&groups, 4));
    return 0;
}
```

### C++

```cpp
#include <algorithm>
#include <cassert>
#include <numeric>
#include <vector>

class UnionFind {
public:
    /// Puts each of count items in its own group.
    explicit UnionFind(int count) : parent_(count), size_(count, 1) {
        std::iota(parent_.begin(), parent_.end(), 0);
    }

    /// Returns the representative of item's group, shortening the path.
    int find(int item) {
        while (parent_[item] != item) item = parent_[item] = parent_[parent_[item]];
        return item;
    }

    /// Merges two groups; returns false if they were already one.
    bool unite(int first, int second) {
        int large = find(first), small = find(second);
        if (large == small) return false;
        if (size_[large] < size_[small]) std::swap(large, small);
        parent_[small] = large;
        size_[large] += size_[small];
        return true;
    }

private:
    std::vector<int> parent_, size_;
};

int main() {
    UnionFind groups(5);
    assert(groups.unite(0, 1) && groups.unite(2, 3) && groups.find(0) != groups.find(3));
    assert(groups.unite(1, 3) && !groups.unite(0, 2));
    assert(groups.find(0) == groups.find(2) && groups.find(0) != groups.find(4));
}
```

### C# (.NET)

```csharp
using static Algorithms;

var groups = new UnionFind(5);
Check(groups.Unite(0, 1) && groups.Unite(2, 3) && groups.Find(0) != groups.Find(3));
Check(groups.Unite(1, 3) && !groups.Unite(0, 2) && groups.Find(0) != groups.Find(4));
Check(HasCycle(3, [(0, 1), (1, 2), (2, 0)]) && !HasCycle(3, [(0, 1), (1, 2)]));

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}

static class Algorithms
{
    // Returns whether the undirected edges contain a cycle: an edge inside one group closes one.
    public static bool HasCycle(int count, IEnumerable<(int, int)> edges)
    {
        var groups = new UnionFind(count);
        return edges.Any(edge => !groups.Unite(edge.Item1, edge.Item2));
    }
}

class UnionFind(int count)
{
    private readonly int[] parent = Enumerable.Range(0, count).ToArray();
    private readonly int[] size = Enumerable.Repeat(1, count).ToArray();

    // Returns the representative of item's group, shortening the path.
    public int Find(int item)
    {
        while (parent[item] != item) item = parent[item] = parent[parent[item]];
        return item;
    }

    // Merges two groups; returns false if they were already one.
    public bool Unite(int first, int second)
    {
        int large = Find(first), small = Find(second);
        if (large == small) return false;
        if (size[large] < size[small]) (large, small) = (small, large);
        parent[small] = large;
        size[large] += size[small];
        return true;
    }
}
```

### Go

```go
package main

type unionFind struct{ parent, size []int }

// newUnionFind puts each of count items in its own group.
func newUnionFind(count int) *unionFind {
	groups := &unionFind{make([]int, count), make([]int, count)}
	for item := range count {
		groups.parent[item], groups.size[item] = item, 1
	}
	return groups
}

// find returns the representative of item's group, shortening the path.
func (u *unionFind) find(item int) int {
	for u.parent[item] != item {
		u.parent[item] = u.parent[u.parent[item]]
		item = u.parent[item]
	}
	return item
}

// unite merges two groups and reports false if they were already one.
func (u *unionFind) unite(first, second int) bool {
	large, small := u.find(first), u.find(second)
	if large == small {
		return false
	}
	if u.size[large] < u.size[small] {
		large, small = small, large
	}
	u.parent[small] = large
	u.size[large] += u.size[small]
	return true
}

// check panics when a condition does not hold.
func check(condition bool) {
	if !condition {
		panic("check failed")
	}
}

func main() {
	groups := newUnionFind(5)
	check(groups.unite(0, 1) && groups.unite(2, 3) && groups.find(0) != groups.find(3))
	check(groups.unite(1, 3) && !groups.unite(0, 2))
	check(groups.find(0) == groups.find(2) && groups.find(0) != groups.find(4))
}
```

### Java

```java
public class Main {
    private final int[] parent;
    private final int[] size;

    /** Puts each of count items in its own group. */
    Main(int count) {
        parent = new int[count];
        size = new int[count];
        for (int item = 0; item < count; item++) {
            parent[item] = item;
            size[item] = 1;
        }
    }

    /** Returns the representative of item's group, shortening the path. */
    int find(int item) {
        while (parent[item] != item) {
            parent[item] = parent[parent[item]];
            item = parent[item];
        }
        return item;
    }

    /** Merges two groups; returns false if they were already one. */
    boolean unite(int first, int second) {
        int large = find(first);
        int small = find(second);
        if (large == small) return false;
        if (size[large] < size[small]) {
            int saved = large;
            large = small;
            small = saved;
        }
        parent[small] = large;
        size[large] += size[small];
        return true;
    }

    /** Throws when a condition does not hold. */
    static void check(boolean condition) {
        if (!condition) throw new AssertionError("check failed");
    }

    public static void main(String[] args) {
        Main groups = new Main(5);
        check(groups.unite(0, 1) && groups.unite(2, 3) && groups.find(0) != groups.find(3));
        check(groups.unite(1, 3) && !groups.unite(0, 2));
        check(groups.find(0) == groups.find(2) && groups.find(0) != groups.find(4));
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';

class UnionFind {
  #parent;
  #size;

  /** Puts each of count items in its own group. */
  constructor(count) {
    this.#parent = Array.from({ length: count }, (_, item) => item);
    this.#size = new Array(count).fill(1);
  }

  /** Returns the representative of item's group, shortening the path. */
  find(item) {
    const parent = this.#parent;
    while (parent[item] !== item) {
      parent[item] = parent[parent[item]];
      item = parent[item];
    }
    return item;
  }

  /** Merges two groups; returns false if they were already one. */
  unite(first, second) {
    let large = this.find(first);
    let small = this.find(second);
    if (large === small) return false;
    if (this.#size[large] < this.#size[small]) [large, small] = [small, large];
    this.#parent[small] = large;
    this.#size[large] += this.#size[small];
    return true;
  }
}

const groups = new UnionFind(5);
assert.ok(groups.unite(0, 1) && groups.unite(2, 3));
assert.notEqual(groups.find(0), groups.find(3));
assert.ok(groups.unite(1, 3) && !groups.unite(0, 2));
assert.notEqual(groups.find(0), groups.find(4));
```

### Rust

```rust
struct UnionFind {
    parent: Vec<usize>,
    size: Vec<usize>,
}

impl UnionFind {
    /// Puts each of count items in its own group.
    fn new(count: usize) -> Self {
        UnionFind { parent: (0..count).collect(), size: vec![1; count] }
    }

    /// Returns the representative of item's group, shortening the path.
    fn find(&mut self, mut item: usize) -> usize {
        while self.parent[item] != item {
            self.parent[item] = self.parent[self.parent[item]];
            item = self.parent[item];
        }
        item
    }

    /// Merges two groups; returns false if they were already one.
    fn unite(&mut self, first: usize, second: usize) -> bool {
        let (mut large, mut small) = (self.find(first), self.find(second));
        if large == small {
            return false;
        }
        if self.size[large] < self.size[small] {
            std::mem::swap(&mut large, &mut small);
        }
        self.parent[small] = large;
        self.size[large] += self.size[small];
        true
    }
}

fn main() {
    let mut groups = UnionFind::new(5);
    assert!(groups.unite(0, 1) && groups.unite(2, 3));
    assert_ne!(groups.find(0), groups.find(3));
    assert!(groups.unite(1, 3) && !groups.unite(0, 2));
    assert_ne!(groups.find(0), groups.find(4));
}
```

## Variants

- **Rollback**: union by size without compression, so the last union can be undone. Used for offline dynamic connectivity.
- **Weighted**: stores an offset to the parent, to answer "how far is a from b?".
- **With group data**: keep a sum, minimum or maximum at each root.
- **Parity**: tracks which of two sides an item is on, to detect odd cycles.

## When to use / signals in a problem

- Connections are only added, with connectivity questions in between.
- Kruskal's minimum spanning tree.
- Detecting a cycle in an undirected graph.
- Merging accounts, islands, or equal variables.
- If connections are also removed, process the queries backwards so that removals become additions.

## Pitfalls

- Joining the items instead of their roots: `parent[a] = b` breaks groups.
- Comparing `parent[a] == parent[b]` instead of calling `find`.
- Reading `size` from an item that is not a root.
- It cannot detect cycles in directed graphs. Use DFS or topological sort.

## Notes

A forest with n vertices and m successful unions has n - m groups. This gives a quick count of connected components.
