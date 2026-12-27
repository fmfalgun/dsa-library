---
slug: segment-tree
kind: concept
title: Segment tree
summary: A binary tree over array ranges that answers sum, minimum or maximum queries and handles updates in O(log n).
type: data-structure
aliases: [segtree]
complexity:
  build: {time: "O(n)", space: "O(n)"}
  range-query: {time: "O(log n)", space: "O(1)"}
  point-update: {time: "O(log n)", space: "O(1)"}
  range-update-lazy: {time: "O(log n)", space: "O(log n)"}
prerequisites: [divide-and-conquer, binary-tree]
related: [heap]
tags: [segment-trees, trees, arrays]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

A company wants sales totals for any period, and past figures are sometimes corrected. Adding up all days each time is slow. Keep totals per week, month and year instead. A long period is a few of these blocks, and a correction changes only one block of each size.

## How it works

Each leaf holds one array item. Each inner node holds the combined value of its two children. The root covers the whole array.

For sums over `[2, 1, 5, 3]`:

```text
             11 [0..3]
           /          \
      3 [0..1]      8 [2..3]
       /    \        /    \
      2      1      5      3
```

- **Update** an item: change the leaf, then recompute every node on the way up. That is log2(n) nodes.
- **Query** a range: it is covered by at most about 2 log2(n) nodes. The sum of positions 1 to 3 is 1 + 8 = 9.

**What can be combined?** Any associative operation: sum, minimum, maximum, gcd, product, XOR, matrix product. You also need an identity value for empty ranges: 0 for a sum, infinity for a minimum.

**Lazy propagation** makes range updates fast. When an update covers a node's whole range, change that node and leave a note for its children. Pass the note down only when a later operation needs to go below that node.

**Layout.** In the bottom-up version, the leaves are at positions n to 2n - 1, and node i has children 2i and 2i + 1. The parent is i // 2.

## Operations and complexity

| Structure | Build | Range query | Point update | Range update |
| --- | --- | --- | --- | --- |
| plain array | none | O(n) | O(1) | O(n) |
| prefix sums | O(n) | O(1) | O(n) | O(n) |
| Fenwick tree | O(n) | O(log n) | O(log n) | O(log n) for sums |
| segment tree | O(n) | O(log n) | O(log n) | O(log n) with lazy notes |
| sparse table | O(n log n) | O(1) for min and max | rebuild | rebuild |

The bottom-up version uses 2n cells. The recursive version is usually given 4n.

## Implementation

```python
"""Segment trees: bottom-up for point updates, recursive with lazy notes for range updates."""


class SegmentTree:
    """Range queries for any associative operation, with point updates."""

    def __init__(self, values, combine, identity):
        """Build the tree in O(n); identity must not change values when combined."""
        self._size = len(values)
        self._combine = combine
        self._identity = identity
        self._nodes = [identity] * self._size + list(values)
        for index in range(self._size - 1, 0, -1):
            self._nodes[index] = combine(self._nodes[2 * index], self._nodes[2 * index + 1])

    def update(self, position, value):
        """Replace the item at position."""
        index = position + self._size
        self._nodes[index] = value
        while index > 1:
            index //= 2
            self._nodes[index] = self._combine(self._nodes[2 * index], self._nodes[2 * index + 1])

    def query(self, start, stop):
        """Return the combined value of the items in [start, stop)."""
        left_result = right_result = self._identity
        left, right = start + self._size, stop + self._size
        while left < right:
            if left % 2 == 1:  # a right child: take it and move past it
                left_result = self._combine(left_result, self._nodes[left])
                left += 1
            if right % 2 == 1:
                right -= 1
                right_result = self._combine(self._nodes[right], right_result)
            left //= 2
            right //= 2
        return self._combine(left_result, right_result)


class RangeAddTree:
    """Sums over ranges, with "add to every item of a range" updates."""

    def __init__(self, size):
        """Create size items, all zero."""
        self._size = size
        self._sums = [0] * (4 * size)
        self._notes = [0] * (4 * size)  # amount each node still owes its children

    def add(self, start, stop, amount):
        """Add amount to every item in [start, stop)."""
        self._add(1, (0, self._size), (start, stop), amount)

    def total(self, start, stop):
        """Return the sum of the items in [start, stop)."""
        return self._total(1, (0, self._size), (start, stop))

    def _add(self, node, covered, wanted, amount):
        """Apply amount to the overlap of the node's range and the wanted range."""
        low, high = covered
        overlap = min(high, wanted[1]) - max(low, wanted[0])
        if overlap <= 0:
            return
        self._sums[node] += overlap * amount
        if overlap == high - low:
            self._notes[node] += amount
            return
        middle = (low + high) // 2
        self._add(2 * node, (low, middle), wanted, amount)
        self._add(2 * node + 1, (middle, high), wanted, amount)

    def _total(self, node, covered, wanted):
        """Return the sum over the overlap of the node's range and the wanted range."""
        low, high = covered
        overlap = min(high, wanted[1]) - max(low, wanted[0])
        if overlap <= 0:
            return 0
        if overlap == high - low:
            return self._sums[node]
        middle = (low + high) // 2
        below = self._total(2 * node, (low, middle), wanted) + self._total(2 * node + 1, (middle, high), wanted)
        return below + overlap * self._notes[node]


sums = SegmentTree([2, 1, 5, 3], lambda first, second: first + second, 0)
assert sums.query(1, 4) == 9 and sums.query(2, 2) == 0
sums.update(1, 10)
assert sums.query(0, 4) == 20
minimums = SegmentTree([4, 2, 7, 1, 9], min, float("inf"))
assert minimums.query(0, 3) == 2 and minimums.query(2, 5) == 1

lazy, plain = RangeAddTree(10), [0] * 10
for start, stop, amount in [(0, 5, 3), (2, 9, 4), (4, 5, -1), (0, 10, 2)]:
    lazy.add(start, stop, amount)
    plain[start:stop] = [value + amount for value in plain[start:stop]]
assert all(lazy.total(low, high) == sum(plain[low:high]) for low in range(10) for high in range(low, 11))
```

`RangeAddTree` never moves its notes down. A query adds them on its way instead. This works for adding, because the order of additions does not matter. For updates such as "set all to x", the notes must be pushed down.

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>
#include <limits.h>

enum { SIZE = 6 }; /* leaves are tree[SIZE..2 * SIZE), and tree[i] covers tree[2i] and tree[2i + 1] */

/* Returns the smaller of two ints. */
static int smaller(int first, int second) { return first < second ? first : second; }

/* Fills the inner nodes from the leaves. */
void build(int *tree) {
    for (int node = SIZE - 1; node > 0; node--) tree[node] = smaller(tree[2 * node], tree[2 * node + 1]);
}

/* Replaces one value and repairs the nodes above it. */
void update(int *tree, int position, int value) {
    tree[position += SIZE] = value;
    while (position /= 2) tree[position] = smaller(tree[2 * position], tree[2 * position + 1]);
}

/* Returns the minimum of the positions [start, stop), or INT_MAX when empty. */
int minimum(const int *tree, int start, int stop) {
    int result = INT_MAX;
    for (start += SIZE, stop += SIZE; start < stop; start /= 2, stop /= 2) {
        if (start % 2 == 1) result = smaller(result, tree[start++]);
        if (stop % 2 == 1) result = smaller(result, tree[--stop]);
    }
    return result;
}

int main(void) {
    int tree[2 * SIZE] = {[SIZE] = 5, 2, 8, 1, 9, 3};
    build(tree);
    assert(minimum(tree, 0, 3) == 2 && minimum(tree, 0, 6) == 1 && minimum(tree, 2, 3) == 8);
    update(tree, 3, 7);
    assert(minimum(tree, 0, 6) == 2 && minimum(tree, 2, 5) == 7);
    return 0;
}
```

### C++

```cpp
#include <algorithm>
#include <cassert>
#include <vector>

/// Range additions and range sums in O(log n), with amounts parked at whole ranges.
class RangeAddTree {
public:
    explicit RangeAddTree(int size) : size_(size), sum_(4 * size), parked_(4 * size) {}

    /// Adds amount to every value in [start, stop).
    void add(int start, int stop, long long amount) { add(1, 0, size_, {start, stop, amount}); }

    /// Returns the sum of the values in [start, stop).
    long long total(int start, int stop) const { return total(1, 0, size_, {start, stop, 0}); }

private:
    struct Request {
        int start, stop;
        long long amount;
    };

    /// Handles the part of a request inside [low, high), which node covers.
    void add(int node, int low, int high, const Request& request) {
        const int from = std::max(low, request.start), to = std::min(high, request.stop);
        if (from >= to) return;
        sum_[node] += request.amount * (to - from);
        if (from == low && to == high) {
            parked_[node] += request.amount;  // the nodes below do not know about it
            return;
        }
        const int middle = (low + high) / 2;
        add(2 * node, low, middle, request);
        add(2 * node + 1, middle, high, request);
    }

    /// Returns the requested part of the sum of [low, high), which node covers.
    long long total(int node, int low, int high, const Request& request) const {
        const int from = std::max(low, request.start), to = std::min(high, request.stop);
        if (from >= to) return 0;
        if (from == low && to == high) return sum_[node];
        const int middle = (low + high) / 2;
        return parked_[node] * (to - from) + total(2 * node, low, middle, request) +
               total(2 * node + 1, middle, high, request);
    }

    int size_;
    std::vector<long long> sum_, parked_;
};

int main() {
    RangeAddTree tree(8);
    tree.add(0, 8, 1);
    tree.add(2, 5, 10);
    assert(tree.total(0, 8) == 38 && tree.total(4, 6) == 12 && tree.total(5, 8) == 3);
}
```

### C# (.NET)

```csharp
using static Algorithms;

var tree = MinimumTree([5, 2, 8, 1, 9, 3]);
Check(tree.Query(0, 3) == 2 && tree.Query(0, 6) == 1);
tree.Update(3, 7);
Check(tree.Query(0, 6) == 2 && tree.Query(2, 5) == 7);

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}

static class Algorithms
{
    // Returns a tree that answers questions about the smallest value of a range.
    public static SegmentTree<int> MinimumTree(int[] values) => new(values, Math.Min, int.MaxValue);
}

class SegmentTree<T>
{
    private readonly T[] tree; // the leaves are the second half; node i covers nodes 2i and 2i + 1
    private readonly int size;
    private readonly Func<T, T, T> combine;
    private readonly T identity;

    // Builds the tree; combine must be associative and commutative, and identity changes nothing.
    public SegmentTree(T[] values, Func<T, T, T> combine, T identity)
    {
        (size, this.combine, this.identity) = (values.Length, combine, identity);
        tree = [.. Enumerable.Repeat(identity, size), .. values];
        for (var node = size - 1; node > 0; node--) tree[node] = combine(tree[2 * node], tree[2 * node + 1]);
    }

    // Replaces one value and repairs the nodes above it.
    public void Update(int position, T value)
    {
        tree[position += size] = value;
        for (position /= 2; position > 0; position /= 2) tree[position] = combine(tree[2 * position], tree[2 * position + 1]);
    }

    // Combines the values of the positions [start, stop).
    public T Query(int start, int stop)
    {
        var result = identity;
        for (start += size, stop += size; start < stop; start /= 2, stop /= 2)
        {
            if (start % 2 == 1) result = combine(result, tree[start++]);
            if (stop % 2 == 1) result = combine(result, tree[--stop]);
        }
        return result;
    }
}
```

### Go

```go
package main

import "math"

// segmentTree answers minimum queries; the leaves are the second half of the slice.
type segmentTree []int

// newSegmentTree builds the tree in O(n); node i covers nodes 2i and 2i+1.
func newSegmentTree(values []int) segmentTree {
	tree := append(make(segmentTree, len(values)), values...)
	for node := len(values) - 1; node > 0; node-- {
		tree[node] = min(tree[2*node], tree[2*node+1])
	}
	return tree
}

// update replaces one value and repairs the nodes above it.
func (t segmentTree) update(position, value int) {
	position += len(t) / 2
	t[position] = value
	for position /= 2; position > 0; position /= 2 {
		t[position] = min(t[2*position], t[2*position+1])
	}
}

// minimum returns the smallest value of the positions [start, stop).
func (t segmentTree) minimum(start, stop int) int {
	result := math.MaxInt
	for start, stop = start+len(t)/2, stop+len(t)/2; start < stop; start, stop = start/2, stop/2 {
		if start%2 == 1 {
			result = min(result, t[start])
			start++
		}
		if stop%2 == 1 {
			stop--
			result = min(result, t[stop])
		}
	}
	return result
}

// check panics when a condition does not hold.
func check(condition bool) {
	if !condition {
		panic("check failed")
	}
}

func main() {
	tree := newSegmentTree([]int{5, 2, 8, 1, 9, 3})
	check(tree.minimum(0, 3) == 2 && tree.minimum(0, 6) == 1)
	tree.update(3, 7)
	check(tree.minimum(0, 6) == 2 && tree.minimum(2, 5) == 7)
}
```

### Java

```java
public class Main {
    private final int[] tree; // the leaves are the second half; node i covers nodes 2i and 2i + 1
    private final int size;

    /** Builds a tree for minimum queries in O(n). */
    Main(int[] values) {
        size = values.length;
        tree = new int[2 * size];
        System.arraycopy(values, 0, tree, size, size);
        for (int node = size - 1; node > 0; node--) tree[node] = Math.min(tree[2 * node], tree[2 * node + 1]);
    }

    /** Replaces one value and repairs the nodes above it. */
    void update(int position, int value) {
        int node = position + size;
        tree[node] = value;
        for (node /= 2; node > 0; node /= 2) tree[node] = Math.min(tree[2 * node], tree[2 * node + 1]);
    }

    /** Returns the smallest value of the positions [start, stop). */
    int minimum(int start, int stop) {
        int result = Integer.MAX_VALUE;
        for (int left = start + size, right = stop + size; left < right; left /= 2, right /= 2) {
            if (left % 2 == 1) result = Math.min(result, tree[left++]);
            if (right % 2 == 1) result = Math.min(result, tree[--right]);
        }
        return result;
    }

    /** Throws when a condition does not hold. */
    static void check(boolean condition) {
        if (!condition) throw new AssertionError("check failed");
    }

    public static void main(String[] args) {
        Main tree = new Main(new int[] {5, 2, 8, 1, 9, 3});
        check(tree.minimum(0, 3) == 2 && tree.minimum(0, 6) == 1);
        tree.update(3, 7);
        check(tree.minimum(0, 6) == 2 && tree.minimum(2, 5) == 7);
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';

class SegmentTree {
  #tree; // the leaves are the second half; node i covers nodes 2i and 2i + 1
  #size;
  #combine;

  /** Builds the tree; combine must be associative and commutative, like Math.min. */
  constructor(values, combine) {
    this.#size = values.length;
    this.#combine = combine;
    this.#tree = [...values, ...values];
    for (let node = this.#size - 1; node > 0; node -= 1) this.#repair(node);
  }

  /** Recomputes one node from its children. */
  #repair(node) {
    this.#tree[node] = this.#combine(this.#tree[2 * node], this.#tree[2 * node + 1]);
  }

  /** Replaces one value and repairs the nodes above it. */
  update(position, value) {
    let node = position + this.#size;
    this.#tree[node] = value;
    for (node >>= 1; node > 0; node >>= 1) this.#repair(node);
  }

  /** Combines the values of the non-empty range [start, stop). */
  query(start, stop) {
    const parts = [];
    for (let left = start + this.#size, right = stop + this.#size; left < right; left >>= 1, right >>= 1) {
      if (left & 1) parts.push(this.#tree[left++]);
      if (right & 1) parts.push(this.#tree[--right]);
    }
    return parts.reduce((first, second) => this.#combine(first, second));
  }
}

const tree = new SegmentTree([5, 2, 8, 1, 9, 3], Math.min);
assert.equal(tree.query(0, 3), 2);
assert.equal(tree.query(0, 6), 1);
tree.update(3, 7);
assert.equal(tree.query(2, 5), 7);
```

### Rust

```rust
/// Answers minimum queries; the leaves are the second half, node i covers nodes 2i and 2i + 1.
struct SegmentTree {
    tree: Vec<i32>,
    size: usize,
}

impl SegmentTree {
    /// Builds the tree in O(n).
    fn new(values: &[i32]) -> Self {
        let mut tree = [values, values].concat();
        for node in (1..values.len()).rev() {
            tree[node] = tree[2 * node].min(tree[2 * node + 1]);
        }
        SegmentTree { tree, size: values.len() }
    }

    /// Replaces one value and repairs the nodes above it.
    fn update(&mut self, position: usize, value: i32) {
        let mut node = position + self.size;
        self.tree[node] = value;
        while node > 1 {
            node /= 2;
            self.tree[node] = self.tree[2 * node].min(self.tree[2 * node + 1]);
        }
    }

    /// Returns the smallest value of the positions start..stop, or None when empty.
    fn minimum(&self, start: usize, stop: usize) -> Option<i32> {
        let (mut left, mut right) = (start + self.size, stop + self.size);
        let mut parts = Vec::new();
        while left < right {
            if left % 2 == 1 {
                parts.push(self.tree[left]);
                left += 1;
            }
            if right % 2 == 1 {
                right -= 1;
                parts.push(self.tree[right]);
            }
            (left, right) = (left / 2, right / 2);
        }
        parts.into_iter().min()
    }
}

fn main() {
    let mut tree = SegmentTree::new(&[5, 2, 8, 1, 9, 3]);
    assert_eq!((tree.minimum(0, 3), tree.minimum(0, 6), tree.minimum(2, 2)), (Some(2), Some(1), None));
    tree.update(3, 7);
    assert_eq!(tree.minimum(2, 5), Some(7));
}
```

## Variants

- **Dynamic**: creates nodes only when needed, for positions up to 10^9.
- **Persistent**: keeps old versions, adding O(log n) nodes per update.
- **Merge sort tree**: each node stores its range sorted, to count values below x in a range.
- **Two-dimensional**: a tree of trees, with O(log^2 n) queries.
- **Descending**: walks down from the root to find, for example, the first position where a prefix sum reaches x.

## When to use / signals in a problem

- Many range queries mixed with updates.
- Minimum or maximum with updates, which prefix sums cannot do.
- Without updates, prefix sums (for sums) or a sparse table (for min and max) are simpler.
- For sums with point updates only, a Fenwick tree is shorter.

## Pitfalls

- Mixing `[start, stop)` with `[start, stop]`.
- A wrong identity, such as 0 for a minimum.
- Combining in the wrong order for operations like matrix product. That is why `query` keeps two results.
- Too small an array for the recursive version. Use 4n.
- Forgetting to multiply by the range length when adding to a sum node.

## Notes

At most two nodes per level are only partly covered by a query, the ones at its left and right ends. This is why a query takes O(log n) steps and not more.
