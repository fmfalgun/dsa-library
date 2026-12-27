---
slug: arrays
kind: concept
title: Arrays
summary: A contiguous block of same-sized elements addressed by index in constant time.
type: data-structure
aliases: [array, list (fixed-size)]
complexity:
  access: {time: "O(1)", space: "O(1)"}
  insert-middle: {time: "O(n)", space: "O(1)"}
  search-unsorted: {time: "O(n)", space: "O(1)"}
tags: [arrays]
status: draft
show_on: [portfolio]
created: 2026-11-18
updated: 2026-12-27
---

## Intuition

Elements sit next to each other in memory, so the address of element `i` is `base + i * size`. That is why indexing is O(1) and why inserting in the middle is O(n): everything after the gap must shift.

## How it works

A fixed block of memory; dynamic arrays (Python `list`, C++ `vector`) over-allocate and re-allocate when full, giving amortized O(1) appends.

## Operations and complexity

See the complexity table in the front matter.

## Implementation

The operations that a built-in list hides, on a fixed block of slots:

```python
"""Insert, delete and rotate on a fixed-size array, moving items by hand."""


def insert_at(slots, count, index, value):
    """Insert value at index among the first count slots; return the new count."""
    if count == len(slots):
        raise OverflowError("the array is full")
    if not 0 <= index <= count:
        raise IndexError("index out of range")
    for position in range(count, index, -1):  # from the back, so nothing is overwritten
        slots[position] = slots[position - 1]
    slots[index] = value
    return count + 1


def delete_at(slots, count, index):
    """Delete the item at index among the first count slots; return the new count."""
    if not 0 <= index < count:
        raise IndexError("index out of range")
    for position in range(index, count - 1):
        slots[position] = slots[position + 1]
    slots[count - 1] = None
    return count - 1


def rotate_left(values, steps):
    """Rotate values in place with three reversals: O(n) time and O(1) extra space."""
    if not values:
        return
    steps %= len(values)

    def reverse(low, high):
        """Reverse values[low..high] in place."""
        while low < high:
            values[low], values[high] = values[high], values[low]
            low, high = low + 1, high - 1

    reverse(0, steps - 1)
    reverse(steps, len(values) - 1)
    reverse(0, len(values) - 1)


slots = [5, 1, 4, 2, None]
assert insert_at(slots, 4, 1, 9) == 5 and slots == [5, 9, 1, 4, 2]
assert delete_at(slots, 5, 0) == 4 and slots == [9, 1, 4, 2, None]
numbers = [1, 2, 3, 4, 5]
rotate_left(numbers, 2)
assert numbers == [3, 4, 5, 1, 2]
```

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>
#include <stdbool.h>
#include <string.h>

/* Inserts value at index, shifting later items right. Returns false if the array is full. */
bool insert_at(int *slots, size_t capacity, size_t *count, size_t index, int value) {
    if (*count == capacity || index > *count) return false;
    memmove(&slots[index + 1], &slots[index], (*count - index) * sizeof *slots);
    slots[index] = value;
    ++*count;
    return true;
}

/* Reverses values[low..high). */
static void reverse(int *values, size_t low, size_t high) {
    while (low + 1 < high) {
        int saved = values[low];
        values[low++] = values[--high];
        values[high] = saved;
    }
}

/* Rotates left by steps with three reversals and O(1) extra space. */
void rotate_left(int *values, size_t count, size_t steps) {
    if (count == 0) return;
    steps %= count;
    reverse(values, 0, steps);
    reverse(values, steps, count);
    reverse(values, 0, count);
}

int main(void) {
    int slots[5] = {1, 2, 4, 5}, inserted[] = {1, 2, 3, 4, 5}, rotated[] = {3, 4, 5, 1, 2};
    size_t count = 4;
    assert(insert_at(slots, 5, &count, 2, 3) && memcmp(slots, inserted, sizeof slots) == 0);
    assert(!insert_at(slots, 5, &count, 0, 9)); /* full */
    rotate_left(slots, 5, 2);
    assert(memcmp(slots, rotated, sizeof slots) == 0);
    return 0;
}
```

### C++

```cpp
#include <algorithm>
#include <array>
#include <cassert>
#include <vector>

/// Rotates left by steps with three reversals and O(1) extra space.
void rotate_left(std::vector<int>& values, std::size_t steps) {
    if (values.empty()) return;
    auto middle = values.begin() + steps % values.size();
    std::reverse(values.begin(), middle);
    std::reverse(middle, values.end());
    std::reverse(values.begin(), values.end());  // the library version is std::rotate
}

int main() {
    std::array<int, 3> fixed{7, 8, 9};  // the size is part of the type
    assert(fixed.size() == 3 && fixed[1] == 8);
    std::vector<int> values{1, 2, 4, 5};
    values.insert(values.begin() + 2, 3);  // O(n): later items shift
    rotate_left(values, 2);
    assert((values == std::vector{3, 4, 5, 1, 2}));
    values.erase(values.begin());  // O(n) as well
    assert((values == std::vector{4, 5, 1, 2}));
}
```

### C# (.NET)

```csharp
using static Algorithms;

int[] values = [1, 2, 3, 4, 5];
RotateLeft(values, 2);
Check(values.SequenceEqual([3, 4, 5, 1, 2]) && values[^1] == 2);
Check(values[1..3].SequenceEqual([4, 5])); // a range makes a copy
var grid = new int[2, 3]; // one block with two dimensions
grid[1, 2] = 7;
Check(grid.Length == 6 && grid.GetLength(1) == 3);

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}

static class Algorithms
{
    // Rotates left by steps with three reversals and O(1) extra space.
    public static void RotateLeft(int[] values, int steps)
    {
        if (values.Length == 0) return;
        steps %= values.Length;
        Array.Reverse(values, 0, steps);
        Array.Reverse(values, steps, values.Length - steps);
        Array.Reverse(values);
    }
}
```

### Go

```go
package main

import "slices"

// rotateLeft rotates by steps with three reversals and O(1) extra space.
func rotateLeft(values []int, steps int) {
	if len(values) == 0 {
		return
	}
	steps %= len(values)
	slices.Reverse(values[:steps])
	slices.Reverse(values[steps:])
	slices.Reverse(values)
}

// check panics when a condition does not hold.
func check(condition bool) {
	if !condition {
		panic("check failed")
	}
}

func main() {
	fixed := [3]int{7, 8, 9}
	copied := fixed // an array is a value: this copies it
	copied[0] = 0
	check(fixed[0] == 7)
	values := []int{1, 2, 4, 5}
	values = slices.Insert(values, 2, 3) // O(n): later items shift
	rotateLeft(values, 2)
	check(slices.Equal(values, []int{3, 4, 5, 1, 2}))
	part := values[:2] // a slice shares the memory
	part[0] = 9
	check(values[0] == 9)
}
```

### Java

```java
import java.util.*;

public class Main {
    /** Reverses values[low..high). */
    private static void reverse(int[] values, int low, int high) {
        for (high--; low < high; low++, high--) {
            int saved = values[low];
            values[low] = values[high];
            values[high] = saved;
        }
    }

    /** Rotates left by steps with three reversals and O(1) extra space. */
    static void rotateLeft(int[] values, int steps) {
        if (values.length == 0) return;
        steps %= values.length;
        reverse(values, 0, steps);
        reverse(values, steps, values.length);
        reverse(values, 0, values.length);
    }

    /** Throws when a condition does not hold. */
    static void check(boolean condition) {
        if (!condition) throw new AssertionError("check failed");
    }

    public static void main(String[] args) {
        int[] values = {1, 2, 3, 4, 5};
        rotateLeft(values, 2);
        check(Arrays.equals(values, new int[] {3, 4, 5, 1, 2}));
        int[] same = values; // copies the reference, not the array
        same[0] = 9;
        check(values[0] == 9 && values.clone() != values);
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';

/** Rotates left by steps with three reversals. */
function rotateLeft(values, steps) {
  const cut = values.length === 0 ? 0 : steps % values.length;
  const reverse = (low, high) => {
    for (high -= 1; low < high; low += 1, high -= 1) [values[low], values[high]] = [values[high], values[low]];
  };
  reverse(0, cut);
  reverse(cut, values.length);
  reverse(0, values.length);
}

const values = [1, 2, 4, 5];
values.splice(2, 0, 3); // insert: O(n)
assert.deepEqual(values, [1, 2, 3, 4, 5]);
rotateLeft(values, 2);
assert.deepEqual(values, [3, 4, 5, 1, 2]);
values.splice(0, 1); // delete: O(n)
assert.deepEqual(values, [4, 5, 1, 2]);
const fixed = new Int32Array(3); // a true fixed-size array of 32-bit ints
assert.equal(fixed.length, 3);
```

### Rust

```rust
/// Rotates left by steps with three reversals and O(1) extra space.
fn rotate_left(values: &mut [i32], steps: usize) {
    if values.is_empty() {
        return;
    }
    let cut = steps % values.len();
    values[..cut].reverse();
    values[cut..].reverse();
    values.reverse(); // the library version is values.rotate_left(cut)
}

fn main() {
    let fixed: [i32; 3] = [7, 8, 9]; // the size is part of the type
    assert_eq!(fixed.get(3), None); // get checks the index; fixed[3] would not compile
    let mut values = vec![1, 2, 4, 5];
    values.insert(2, 3); // O(n): later items shift
    rotate_left(&mut values, 2);
    assert_eq!(values, [3, 4, 5, 1, 2]);
    assert_eq!(values.remove(0), 3); // O(n) as well
}
```

## Variants

- **Dynamic array**: grows when full. See dynamic-array.
- **Two-dimensional array**: stored row by row (C, NumPy by default) or column by column (Fortran).
- **Jagged array**: an array of rows with different lengths.
- **Circular buffer**: indices wrap around. See queue.
- **Sparse array**: stores only the items that are not zero, for example in a hash table.
- **Bit array**: one bit per item, for compact sets.

## When to use / signals in a problem

Input is a sequence and positions matter; many problems add a window, two indices or a prefix array on top.

## Pitfalls

Off-by-one at the ends, mutating while iterating, assuming O(1) insert at the front.

## Notes

Cache behaviour is covered under "Memory and performance" below.

### 2026-11-24 — Worked example, full operations table, six lenses

**Worked example.** `a = [5, 1, 4, 2]`, 4-byte ints, `base = 1000`: addresses 1000, 1004, 1008, 1012. `a[3]` is `1000 + 3 * 4 = 1012`, one multiply and one add. `insert(1, 9)` shifts indices 3, 2, 1 one slot right (from the back, so nothing is overwritten), then writes 9, giving `[5, 9, 1, 4, 2]`: n - i = 3 moves. A 2-D row-major `a[i][j]` with R rows and C columns sits at `base + (i * C + j) * size`.

**Operations** (n = length; the dynamic column is covered in dynamic-array):

| Operation | Static array | Dynamic array |
| --- | --- | --- |
| read/write `a[i]` | O(1) | O(1) |
| append at end | not supported | O(1) amortized, O(n) worst |
| insert/delete at i | O(n - i) | O(n - i) |
| search unsorted | O(n) | O(n) |
| search sorted (binary search) | O(log n) | O(log n) |
| space | O(n) | O(n), capacity at most about 2n with doubling |

**Interview prep.** One-line explanation: contiguous memory, so indexing is O(1) by address arithmetic, but changing the structure in the middle is O(n) because of shifting. Patterns that run on arrays:

| Signal in the problem | Pattern |
| --- | --- |
| sorted input, pair or triple sum | two-pointers |
| contiguous subarray under a limit | sliding-window |
| many range-sum queries | prefix sums |
| many range updates, then reads | difference array |
| maximum subarray sum | Kadane's algorithm |
| values in 1..n, find missing or duplicate | cyclic sort, or index as hash (negate `a[v - 1]`) |
| partition by 2 or 3 keys in place | Dutch national flag |
| first or last position where a monotone condition holds | binary search |
| next greater or smaller element | monotonic stack |

Common follow-ups: O(1) extra space or in place; sorted, duplicates or negatives; data too big for memory or arriving as a stream; overflow of sums.

**Competitive programming.**
- 256 MB holds about 6.4e7 32-bit ints or 3.2e7 64-bit ones; `int[5000][5000]` is 100 MB.
- C++ global arrays are zero-initialised and not limited by stack size; a large local array overflows the stack (runtime error).
- Prefix array with a sentinel: `p[0] = 0`, `p[i + 1] = p[i] + a[i]`, sum of `a[l..r]` = `p[r + 1] - p[l]`, no special case for `l = 0`.
- Coordinate compression: values up to 1e9 but only n distinct, so sort, dedupe and map to indices 0..n-1.
- Counting array instead of sorting or hashing when the value range is up to about 1e7.
- Python: read input with `sys.stdin.buffer`, build lists with comprehensions, use `itertools.accumulate` for prefix sums.

**Theory and proofs.**
- O(1) access relies on the RAM model: address arithmetic and reading any cell are unit cost.
- Searching an unsorted array is Ω(n) by an adversary argument: if fewer than n cells are read, the adversary places the target in an unread cell or nowhere, and both answers are consistent with what was read.
- Searching a sorted array is Ω(log n) comparisons: the decision tree needs n + 1 leaves (n positions plus "absent"), so its depth is at least log2(n + 1).
- Amortized O(1) append for dynamic arrays is proved in dynamic-array and amortized-analysis.

**Real-world systems.**

| Where | How arrays are used |
| --- | --- |
| Operating systems | page tables indexed by virtual page number, file descriptor tables, interrupt vector table |
| Networking | NIC receive and transmit ring buffers (circular arrays indexed mod size) |
| Databases | column stores such as Apache Arrow and Parquet keep each column as a typed array; B-tree nodes are sorted arrays of keys |
| Compilers and runtimes | stack frames, `switch` jump tables, bytecode arrays, vtables |
| Structures built on arrays | binary heap, open-addressing hash table, circular deque, Fenwick tree, segment tree |
| GPUs and ML | tensors are flat arrays plus shape and stride metadata (NumPy, PyTorch) |

**Memory and performance.**
- A cache line is 64 bytes (16 ints). A sequential scan uses every byte fetched, and the hardware prefetcher detects the stride. A linked list has the same O(n) traversal but jumps to scattered addresses, often 10x or more slower in practice.
- Row-major (C, C++, NumPy default) vs column-major (Fortran, MATLAB, Julia): the inner loop should walk the contiguous dimension. In C, `for i: for j: a[i][j]` is sequential; swapping the loops strides a whole row per step.
- Array of structs vs struct of arrays: separate `xs[]`, `ys[]`, `zs[]` win when a loop touches one field, and vectorise better.
- Contiguous same-typed data allows SIMD: 4 to 16 elements per instruction with AVX2 or AVX-512, often auto-vectorised by the compiler.
- A Python `list` is an array of pointers to objects, so values are not contiguous; `array.array` and NumPy store raw values, about 4 to 8 times smaller and cache-friendly.

**Dynamic arrays.** Growth factors, resize rules and the 1.5x vs 2x argument are in dynamic-array.

**More pitfalls.**
- Mixing half-open `[l, r)` and closed `[l, r]` ranges; pick one convention per problem.
- Python `[[0] * m] * n` makes n references to the same row; use `[[0] * m for _ in range(n)]`.
- Python `a[-1]` silently returns the last element, hiding bugs where an index reaches -1.
- `int` overflow on sums in C++ and Java; use 64-bit types.

**Often confused with.** Linked list (O(1) splice, no O(1) indexing); Python `list` (a dynamic array of pointers); `array.array` and NumPy arrays (typed and contiguous).
