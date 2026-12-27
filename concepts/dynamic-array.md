---
slug: dynamic-array
kind: concept
title: Dynamic array
summary: An array that over-allocates and copies into a larger block when full, giving amortized O(1) append at the end.
type: data-structure
aliases: [resizable array, growable array, vector]
complexity:
  access: {time: "O(1)", space: "O(1)"}
  append: {time: "O(1) amortized, O(n) worst", space: "O(1) amortized"}
  pop-end: {time: "O(1) amortized", space: "O(1)"}
  insert-middle: {time: "O(n)", space: "O(1)"}
variant_of: arrays
prerequisites: [amortized-analysis]
tags: [arrays, complexity]
status: draft
show_on: [portfolio]
created: 2026-11-24
updated: 2026-11-24
---

## Intuition

A plain array cannot grow in place, because the memory right after it may already be taken. A dynamic array keeps a length `n` and a larger capacity `cap`. Appends fill the spare slots for free. When `n == cap`, it allocates a block `r` times bigger (usually 1.5 or 2), copies everything over and frees the old block. The rare O(n) copy is spread over the many cheap appends before it.

## How it works

State: a backing array of size `cap`, and `n` slots in use.

- `append(x)`: if `n == cap`, resize to `r * cap`; write `x` at index `n`; `n += 1`.
- `pop()`: `n -= 1`; if `n <= cap / 4`, resize to `cap / 2`.
- `insert(i, x)`: grow if full, shift `a[i..n-1]` one slot right (from the back), write `x`.

Trace with doubling, starting at cap 1: append 5, 1, 4, 2 grows cap 1 -> 2 -> 4. `insert(1, 9)` finds it full, grows to 8, shifts 3 elements and gives `[5, 9, 1, 4, 2]`. Three pops leave `n = 2 <= 8 / 4`, so it shrinks to cap 4.

## Operations and complexity

n = number of elements, r = growth factor.

| Operation | Time | Notes |
| --- | --- | --- |
| read/write `a[i]` | O(1) | address arithmetic, as in arrays |
| append | O(1) amortized, O(n) worst | worst case is the resize copy |
| pop at end | O(1) amortized | with the shrink-at-quarter rule |
| insert/delete at i | O(n - i) | shifting dominates |
| space | O(n) | capacity at most about r * n |

Doubling: over n appends the copies total 1 + 2 + 4 + ... < 2n, so total work is O(n). Any r > 1 gives total copies at most n / (r - 1). Growing by a constant c instead gives O(n^2) total, so O(n) per append. The potential-method proof is in amortized-analysis.

## Implementation

```python
class DynArray:
    def __init__(self):
        self.n, self.cap, self.a = 0, 1, [None]

    def _resize(self, cap):
        b = [None] * cap
        for i in range(self.n):
            b[i] = self.a[i]
        self.a, self.cap = b, cap

    def append(self, x):
        if self.n == self.cap:
            self._resize(2 * self.cap)
        self.a[self.n] = x
        self.n += 1

    def insert(self, i, x):
        if not 0 <= i <= self.n:
            raise IndexError
        if self.n == self.cap:
            self._resize(2 * self.cap)
        for j in range(self.n, i, -1):
            self.a[j] = self.a[j - 1]
        self.a[i] = x
        self.n += 1

    def pop(self):
        if self.n == 0:
            raise IndexError
        self.n -= 1
        x = self.a[self.n]
        self.a[self.n] = None
        if 0 < self.n <= self.cap // 4:
            self._resize(self.cap // 2)
        return x

    def __getitem__(self, i):
        if not 0 <= i < self.n:
            raise IndexError
        return self.a[i]
```

Verified by running the trace above on Python 3.13.

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>
#include <stdlib.h>

typedef struct {
    int *slots;
    size_t count, capacity;
} DynamicArray;

/* Appends value, doubling the capacity when full. Aborts when out of memory. */
void append(DynamicArray *array, int value) {
    if (array->count == array->capacity) {
        size_t capacity = array->capacity == 0 ? 1 : 2 * array->capacity;
        int *slots = realloc(array->slots, capacity * sizeof *slots);
        if (slots == NULL) abort();
        array->slots = slots;
        array->capacity = capacity;
    }
    array->slots[array->count++] = value;
}

/* Removes and returns the last item; the array must not be empty. */
int pop(DynamicArray *array) {
    assert(array->count > 0);
    return array->slots[--array->count];
}

int main(void) {
    DynamicArray array = {0};
    for (int value = 0; value < 100; value++) append(&array, value);
    assert(array.count == 100 && array.capacity == 128 && array.slots[42] == 42);
    assert(pop(&array) == 99 && array.count == 99);
    free(array.slots);
    return 0;
}
```

### C++

```cpp
#include <cassert>
#include <memory>
#include <string>
#include <utility>
#include <vector>

/// A small std::vector: owns its memory and doubles when full.
template <typename Item>
class DynamicArray {
public:
    /// Appends value; amortized O(1).
    void append(Item value) {
        if (count_ == capacity_) resize(capacity_ == 0 ? 1 : 2 * capacity_);
        slots_[count_++] = std::move(value);
    }

    /// Removes and returns the last item; the array must not be empty.
    Item pop() { return std::move(slots_[--count_]); }

    Item& operator[](std::size_t index) { return slots_[index]; }
    std::size_t size() const { return count_; }
    std::size_t capacity() const { return capacity_; }

private:
    /// Moves the items into a new block.
    void resize(std::size_t capacity) {
        auto slots = std::make_unique<Item[]>(capacity);
        std::move(slots_.get(), slots_.get() + count_, slots.get());
        slots_ = std::move(slots);
        capacity_ = capacity;
    }

    std::unique_ptr<Item[]> slots_;
    std::size_t count_ = 0, capacity_ = 0;
};

int main() {
    DynamicArray<std::string> words;
    for (int value = 0; value < 100; ++value) words.append(std::to_string(value));
    assert(words.size() == 100 && words.capacity() == 128 && words[42] == "42");
    assert(words.pop() == "99" && words.size() == 99);
}
```

### C# (.NET)

```csharp
using static Algorithms;

var array = new DynamicArray<int>();
for (var value = 0; value < 100; value++) array.Add(value);
Check(array.Count == 100 && array[42] == 42 && array.Pop() == 99 && array.Count == 99);
Check(CapacitiesOfList(20).SequenceEqual([4, 8, 16, 32])); // the built-in list doubles too

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}

static class Algorithms
{
    // Returns the capacities a List goes through while count items are added.
    public static List<int> CapacitiesOfList(int count)
    {
        var values = new List<int>();
        var capacities = new List<int>();
        for (var value = 0; value < count; value++)
        {
            values.Add(value);
            if (capacities.LastOrDefault() != values.Capacity) capacities.Add(values.Capacity);
        }
        return capacities;
    }
}

class DynamicArray<T>
{
    private T[] slots = new T[1];

    public int Count { get; private set; }

    // Reads an item after checking the index.
    public T this[int index] => index >= 0 && index < Count ? slots[index] : throw new ArgumentOutOfRangeException(nameof(index));

    // Appends value, doubling the array when it is full.
    public void Add(T value)
    {
        if (Count == slots.Length) Array.Resize(ref slots, 2 * slots.Length);
        slots[Count++] = value;
    }

    // Removes and returns the last item; throws when empty.
    public T Pop()
    {
        var last = this[Count - 1];
        slots[--Count] = default!; // lets the garbage collector free the object
        return last;
    }
}
```

### Go

```go
package main

// dynamicArray shows what append does for slices.
type dynamicArray struct {
	slots []int // len(slots) is the capacity
	count int
}

// add appends value, doubling the block when it is full.
func (a *dynamicArray) add(value int) {
	if a.count == len(a.slots) {
		bigger := make([]int, max(1, 2*len(a.slots)))
		copy(bigger, a.slots)
		a.slots = bigger
	}
	a.slots[a.count] = value
	a.count++
}

// pop removes and returns the last item; ok is false when empty.
func (a *dynamicArray) pop() (value int, ok bool) {
	if a.count == 0 {
		return 0, false
	}
	a.count--
	return a.slots[a.count], true
}

// check panics when a condition does not hold.
func check(condition bool) {
	if !condition {
		panic("check failed")
	}
}

func main() {
	var array dynamicArray
	for value := range 100 {
		array.add(value)
	}
	check(array.count == 100 && len(array.slots) == 128 && array.slots[42] == 42)
	last, ok := array.pop()
	check(ok && last == 99)
}
```

### Java

```java
import java.util.*;

public class Main {
    private int[] slots = new int[1];
    private int count = 0;

    /** Appends value, doubling the array when it is full. */
    void add(int value) {
        if (count == slots.length) slots = Arrays.copyOf(slots, 2 * slots.length);
        slots[count++] = value;
    }

    /** Returns the item at index; throws when out of range. */
    int get(int index) {
        return slots[Objects.checkIndex(index, count)];
    }

    /** Removes and returns the last item; throws when empty. */
    int pop() {
        int last = get(count - 1);
        count--;
        return last;
    }

    /** Throws when a condition does not hold. */
    static void check(boolean condition) {
        if (!condition) throw new AssertionError("check failed");
    }

    public static void main(String[] args) {
        Main array = new Main();
        for (int value = 0; value < 100; value++) array.add(value);
        check(array.count == 100 && array.slots.length == 128 && array.get(42) == 42);
        check(array.pop() == 99 && array.count == 99);
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';

class DynamicArray {
  #slots = new Int32Array(1); // a typed array has a fixed size, like an array in C
  #count = 0;

  /** Appends value, doubling the block when it is full. */
  push(value) {
    if (this.#count === this.#slots.length) {
      const bigger = new Int32Array(2 * this.#slots.length);
      bigger.set(this.#slots);
      this.#slots = bigger;
    }
    this.#slots[this.#count++] = value;
  }

  /** Returns the item at index, or undefined when out of range. */
  at(index) {
    return index < this.#count ? this.#slots[index] : undefined;
  }

  /** Removes and returns the last item, or undefined when empty. */
  pop() {
    return this.#count === 0 ? undefined : this.#slots[--this.#count];
  }
}

const array = new DynamicArray();
for (let value = 0; value < 100; value += 1) array.push(value);
assert.equal(array.at(42), 42);
assert.equal(array.pop(), 99);
assert.equal(array.at(99), undefined);
```

### Rust

```rust
/// Shows what Vec does, using a boxed slice of fixed length as the block.
struct DynamicArray {
    slots: Box<[i32]>,
    count: usize,
}

impl DynamicArray {
    /// Creates an empty array with room for one item.
    fn new() -> Self {
        DynamicArray { slots: Box::new([0]), count: 0 }
    }

    /// Appends value, doubling the block when it is full.
    fn push(&mut self, value: i32) {
        if self.count == self.slots.len() {
            let mut bigger = vec![0; 2 * self.slots.len()].into_boxed_slice();
            bigger[..self.count].copy_from_slice(&self.slots);
            self.slots = bigger;
        }
        self.slots[self.count] = value;
        self.count += 1;
    }

    /// Removes and returns the last item, or None when empty.
    fn pop(&mut self) -> Option<i32> {
        self.count = self.count.checked_sub(1)?;
        Some(self.slots[self.count])
    }
}

fn main() {
    let mut array = DynamicArray::new();
    assert_eq!(array.pop(), None);
    for value in 0..100 {
        array.push(value);
    }
    assert_eq!((array.count, array.slots.len(), array.slots[42]), (100, 128, 42));
    assert_eq!(array.pop(), Some(99));
}
```

## Variants

Growth factors used by real implementations:

| Implementation | Growth |
| --- | --- |
| CPython `list` | about 1.125 * n + 6 (measured on 3.13: resizes at sizes 1, 5, 9, 17, 25, 33) |
| GCC/Clang `std::vector` | 2x |
| MSVC `std::vector` | 1.5x |
| Java `ArrayList` | 1.5x |
| Go slices | 2x up to 256 elements, then tapering toward 1.25x |

Only the CPython row was measured; the others are from memory and worth checking against the current sources.

Related structures built the same way: circular buffer / array deque (grows like this, indexes mod cap), and the gap buffer used by text editors.

## When to use / signals in a problem

- You need indexing plus growth at the end and do not know n in advance.
- Stacks: push and pop at the end are both O(1) amortized.
- Building an output list element by element.
- If n is known up front, preallocate (`[0] * n` in Python, `reserve(n)` in C++) to skip every resize.

## Pitfalls

- Amortized is not worst case: one append can cost O(n), which matters for hard real-time code.
- Shrinking at half full makes push/pop at the boundary resize every time (thrashing). Shrink at a quarter.
- In C++, a resize moves the buffer, so pointers, references and iterators into a `vector` can dangle after `push_back`.
- Insert or pop at the front is still O(n): `list.insert(0, x)` and `list.pop(0)` in Python. Use `collections.deque` for a queue.
- A Python `list` holds pointers to objects, so the values are not contiguous; `array.array` or NumPy store raw values.

## Notes

Why 1.5 instead of 2: with a growth factor below the golden ratio (about 1.618), the freed old blocks can eventually add up to enough space to reuse for a new block; with 2x they never do. The argument is sound, but how much it helps depends on the allocator, and I am not sure it matters much with modern allocators.
