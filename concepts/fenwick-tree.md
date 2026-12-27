---
slug: fenwick-tree
kind: concept
title: Fenwick tree
summary: An array that uses the lowest set bit of each index to give prefix sums and point updates in O(log n) with little code.
type: data-structure
aliases: [binary indexed tree]
complexity:
  build: {time: "O(n)", space: "O(n)"}
  prefix-sum: {time: "O(log n)", space: "O(1)"}
  point-update: {time: "O(log n)", space: "O(1)"}
prerequisites: [arrays, complexity-analysis]
related: [segment-tree]
tags: [segment-trees, prefix-sums, bit-manipulation]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

Any number is a sum of powers of two: 13 = 8 + 4 + 1. So the sum of the first 13 items can be made from a block of 8, a block of 4 and a block of 1. A Fenwick tree stores exactly the blocks this needs.

## How it works

Positions start at 1. Cell i stores the sum of the last `lowbit(i)` items ending at i, where `lowbit(i) = i & -i` is the value of the lowest set bit.

| i | Binary | lowbit | Cell covers |
| --- | --- | --- | --- |
| 1 | 0001 | 1 | 1 |
| 2 | 0010 | 2 | 1 to 2 |
| 3 | 0011 | 1 | 3 |
| 4 | 0100 | 4 | 1 to 4 |
| 5 | 0101 | 1 | 5 |
| 6 | 0110 | 2 | 5 to 6 |
| 7 | 0111 | 1 | 7 |
| 8 | 1000 | 8 | 1 to 8 |

- **Prefix sum up to i**: add cell i, then remove the lowest bit, `i -= lowbit(i)`, until 0. For 7: cells 7, 6, 4, covering 7, 5 to 6, and 1 to 4.
- **Add to item i**: change cell i, then `i += lowbit(i)`, until past the end. For 3 with n = 8: cells 3, 4, 8. These are all the cells that cover item 3.
- **Range sum l to r**: `prefix(r) - prefix(l - 1)`.

**Why `i & -i` works.** In two's complement, -i flips all bits and adds 1. Everything above the lowest set bit becomes the opposite, and that bit and the zeros below stay the same. The AND keeps only that bit.

## Operations and complexity

| Operation | Time |
| --- | --- |
| prefix sum, range sum | O(log n) |
| add to one item | O(log n) |
| build with n updates | O(n log n) |
| build by passing sums to the parent | O(n) |
| find the first position where the prefix sum reaches x | O(log n), if no item is negative |

Space is n + 1 cells, half or less of what a segment tree needs.

## Implementation

```python
"""Fenwick tree for sums, and its use for counting inversions."""


class FenwickTree:
    """Prefix sums with point updates; positions run from 1 to size."""

    def __init__(self, values):
        """Build in O(n) by passing each cell's sum on to the next cell that covers it."""
        self._cells = [0, *values]
        for index in range(1, len(self._cells)):
            parent = index + (index & -index)
            if parent < len(self._cells):
                self._cells[parent] += self._cells[index]

    def add(self, position, amount):
        """Add amount to the item at position (at least 1)."""
        while position < len(self._cells):
            self._cells[position] += amount
            position += position & -position

    def prefix_sum(self, position):
        """Return the sum of the items 1 .. position; 0 for position 0."""
        total = 0
        while position > 0:
            total += self._cells[position]
            position -= position & -position
        return total

    def range_sum(self, first, last):
        """Return the sum of the items first .. last, both included."""
        return self.prefix_sum(last) - self.prefix_sum(first - 1)


def count_inversions(values):
    """Return the number of pairs that are in the wrong order, in O(n log n)."""
    rank = {value: position for position, value in enumerate(sorted(set(values)), start=1)}
    seen = FenwickTree([0] * len(rank))
    inversions = 0
    for count, value in enumerate(values):
        inversions += count - seen.prefix_sum(rank[value])  # earlier values that are larger
        seen.add(rank[value], 1)
    return inversions


tree = FenwickTree([2, 1, 5, 3, 4, 7, 6, 8])
assert tree.prefix_sum(7) == 28 and tree.range_sum(3, 5) == 12
tree.add(3, 10)
assert tree.range_sum(3, 5) == 22 and tree.prefix_sum(2) == 3
assert count_inversions([5, 2, 4, 6, 1]) == 6
```

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>

enum { SIZE = 6 };

/* Adds amount to the value at position (1..SIZE); tree has SIZE + 1 slots, slot 0 unused. */
void add(long *tree, int position, long amount) {
    for (; position <= SIZE; position += position & -position) tree[position] += amount;
}

/* Returns the sum of the values 1..position. */
long prefix_sum(const long *tree, int position) {
    long sum = 0;
    for (; position > 0; position -= position & -position) sum += tree[position];
    return sum;
}

int main(void) {
    int values[] = {3, 2, -1, 6, 5, 4};
    long tree[SIZE + 1] = {0};
    for (int index = 0; index < SIZE; index++) add(tree, index + 1, values[index]);
    assert(prefix_sum(tree, 4) == 10 && prefix_sum(tree, 6) - prefix_sum(tree, 2) == 14);
    add(tree, 3, 10);
    assert(prefix_sum(tree, 4) == 20 && prefix_sum(tree, 2) == 5);
    return 0;
}
```

### C++

```cpp
#include <cassert>
#include <vector>

class FenwickTree {
public:
    explicit FenwickTree(int size) : tree_(size + 1) {}

    /// Adds amount to the value at position (from 1).
    void add(int position, long long amount) {
        for (; position < static_cast<int>(tree_.size()); position += position & -position) tree_[position] += amount;
    }

    /// Returns the sum of the values 1..position.
    long long prefix_sum(int position) const {
        long long sum = 0;
        for (; position > 0; position -= position & -position) sum += tree_[position];
        return sum;
    }

private:
    std::vector<long long> tree_;
};

/// Counts the pairs that stand in the wrong order; the values must be in 1..values.size().
long long count_inversions(const std::vector<int>& values) {
    FenwickTree seen(static_cast<int>(values.size()));
    long long inversions = 0, count = 0;
    for (int value : values) {
        inversions += count++ - seen.prefix_sum(value);  // earlier values that are larger
        seen.add(value, 1);
    }
    return inversions;
}

int main() {
    FenwickTree tree(4);
    tree.add(1, 3);
    tree.add(4, 6);
    assert(tree.prefix_sum(3) == 3 && tree.prefix_sum(4) == 9);
    assert(count_inversions({3, 1, 2}) == 2 && count_inversions({4, 3, 2, 1}) == 6);
}
```

### C# (.NET)

```csharp
using static Algorithms;

var tree = new FenwickTree(4);
tree.Add(1, 3);
tree.Add(4, 6);
Check(tree.PrefixSum(3) == 3 && tree.PrefixSum(4) == 9);
Check(CountInversions([3, 1, 2]) == 2 && CountInversions([4, 3, 2, 1]) == 6);

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}

static class Algorithms
{
    // Counts the pairs that stand in the wrong order; the values must be in 1..values.Length.
    public static long CountInversions(int[] values)
    {
        var seen = new FenwickTree(values.Length);
        long inversions = 0;
        for (var index = 0; index < values.Length; index++)
        {
            inversions += index - seen.PrefixSum(values[index]); // earlier values that are larger
            seen.Add(values[index], 1);
        }
        return inversions;
    }
}

class FenwickTree(int size)
{
    private readonly long[] tree = new long[size + 1];

    // Adds amount to the value at position (from 1).
    public void Add(int position, long amount)
    {
        for (; position < tree.Length; position += position & -position) tree[position] += amount;
    }

    // Returns the sum of the values 1..position.
    public long PrefixSum(int position)
    {
        long sum = 0;
        for (; position > 0; position -= position & -position) sum += tree[position];
        return sum;
    }
}
```

### Go

```go
package main

// fenwickTree stores sums of ranges; index 0 is unused.
type fenwickTree []int

// add adds amount to the value at position (from 1).
func (t fenwickTree) add(position, amount int) {
	for ; position < len(t); position += position & -position {
		t[position] += amount
	}
}

// prefixSum returns the sum of the values 1..position.
func (t fenwickTree) prefixSum(position int) int {
	sum := 0
	for ; position > 0; position -= position & -position {
		sum += t[position]
	}
	return sum
}

// check panics when a condition does not hold.
func check(condition bool) {
	if !condition {
		panic("check failed")
	}
}

func main() {
	values := []int{3, 2, -1, 6, 5, 4}
	tree := make(fenwickTree, len(values)+1)
	for index, value := range values {
		tree.add(index+1, value)
	}
	check(tree.prefixSum(4) == 10 && tree.prefixSum(6)-tree.prefixSum(2) == 14)
	tree.add(3, 10)
	check(tree.prefixSum(4) == 20)
}
```

### Java

```java
public class Main {
    private final long[] tree;

    /** Creates size zeros. */
    Main(int size) {
        tree = new long[size + 1]; // index 0 is unused
    }

    /** Adds amount to the value at position (from 1). */
    void add(int position, long amount) {
        for (; position < tree.length; position += position & -position) tree[position] += amount;
    }

    /** Returns the sum of the values 1..position. */
    long prefixSum(int position) {
        long sum = 0;
        for (; position > 0; position -= position & -position) sum += tree[position];
        return sum;
    }

    /** Throws when a condition does not hold. */
    static void check(boolean condition) {
        if (!condition) throw new AssertionError("check failed");
    }

    public static void main(String[] args) {
        int[] values = {3, 2, -1, 6, 5, 4};
        Main tree = new Main(values.length);
        for (int index = 0; index < values.length; index++) tree.add(index + 1, values[index]);
        check(tree.prefixSum(4) == 10 && tree.prefixSum(6) - tree.prefixSum(2) == 14);
        tree.add(3, 10);
        check(tree.prefixSum(4) == 20);
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';

class FenwickTree {
  #tree;

  /** Creates size zeros. */
  constructor(size) {
    this.#tree = new Array(size + 1).fill(0); // index 0 is unused
  }

  /** Adds amount to the value at position (from 1). */
  add(position, amount) {
    for (let index = position; index < this.#tree.length; index += index & -index) this.#tree[index] += amount;
  }

  /** Returns the sum of the values 1..position. */
  prefixSum(position) {
    let sum = 0;
    for (let index = position; index > 0; index -= index & -index) sum += this.#tree[index];
    return sum;
  }
}

const tree = new FenwickTree(6);
[3, 2, -1, 6, 5, 4].forEach((value, index) => tree.add(index + 1, value));
assert.equal(tree.prefixSum(4), 10);
assert.equal(tree.prefixSum(6) - tree.prefixSum(2), 14);
tree.add(3, 10);
assert.equal(tree.prefixSum(4), 20);
```

### Rust

```rust
struct FenwickTree {
    tree: Vec<i64>, // index 0 is unused
}

impl FenwickTree {
    /// Creates size zeros.
    fn new(size: usize) -> Self {
        FenwickTree { tree: vec![0; size + 1] }
    }

    /// Adds amount to the value at position (from 1).
    fn add(&mut self, mut position: usize, amount: i64) {
        while position < self.tree.len() {
            self.tree[position] += amount;
            position += position & position.wrapping_neg(); // the lowest set bit
        }
    }

    /// Returns the sum of the values 1..=position.
    fn prefix_sum(&self, mut position: usize) -> i64 {
        let mut sum = 0;
        while position > 0 {
            sum += self.tree[position];
            position &= position - 1; // removes the lowest set bit
        }
        sum
    }
}

fn main() {
    let mut tree = FenwickTree::new(6);
    for (index, value) in [3, 2, -1, 6, 5, 4].into_iter().enumerate() {
        tree.add(index + 1, value);
    }
    assert_eq!((tree.prefix_sum(4), tree.prefix_sum(6) - tree.prefix_sum(2)), (10, 14));
    tree.add(3, 10);
    assert_eq!(tree.prefix_sum(4), 20);
}
```

## Variants

- **Range add, point read**: store differences. Add x at l and -x at r + 1, and read an item as a prefix sum.
- **Range add, range sum**: two Fenwick trees.
- **Two-dimensional**: nested loops, O(log n * log m).
- **Other operations**: XOR works like a sum. Minimum and maximum work only for prefixes, and only if values never get worse.
- **k-th smallest**: with counts per value, walk down the powers of two in O(log n).

## When to use / signals in a problem

- Prefix or range sums mixed with updates.
- Counting inversions, or "how many earlier items are smaller?". Compress large values to ranks first.
- Prefer it to a segment tree when it is enough: shorter code and faster in practice.

## Pitfalls

- Position 0: `0 & -0` is 0, so `add(0, x)` never ends. Always start at 1.
- `add` changes an item by an amount. To set a new value, add the difference to the old one.
- Using it for general range minimum, which cannot be computed by subtracting.
- Overflow of sums in languages with fixed-size integers.

## Notes

It is only a sum over prefixes, so range queries need an operation that can be undone, such as subtraction for sums or XOR for XOR. A segment tree does not have this limit.
