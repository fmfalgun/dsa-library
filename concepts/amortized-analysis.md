---
slug: amortized-analysis
kind: concept
title: Amortized analysis
summary: Bounds the average cost per operation over a worst-case sequence, so rare expensive steps are paid for by many cheap ones.
type: math
aliases: [amortised analysis, amortized cost]
tags: [complexity, proofs]
status: draft
show_on: [portfolio]
created: 2026-11-24
updated: 2026-12-27
---

## Intuition

Some operations are usually cheap but occasionally expensive, like an append that triggers a resize. Amortized analysis proves that any sequence of m operations costs at most m times some bound, even though a single operation may exceed it. Unlike average-case analysis, it uses no probability: the bound holds for every input sequence.

## How it works

Three standard methods:

- Aggregate: bound the total cost T(m) of any m operations, then the amortized cost is T(m) / m.
- Accounting (banker's): charge each operation a fixed fee; cheap operations store credit that later pays for expensive ones. Credit must never go negative.
- Potential: define a potential Phi(state) that never drops below its starting value. Amortized cost = actual cost + Phi(after) - Phi(before). The sum of amortized costs bounds the sum of actual costs.

Worked example, dynamic array with doubling (n elements, capacity cap):

- Aggregate: n appends copy 1 + 2 + 4 + ... < 2n elements in total, plus n writes, so O(n) total and O(1) each.
- Potential: Phi = 2n - cap. An append without a resize costs 1 and raises Phi by 2, so amortized cost 3. An append with a resize (n = cap) costs n + 1, and Phi goes from 2n - n = n to 2(n + 1) - 2n = 2, so amortized cost n + 1 + 2 - n = 3. Every append is amortized O(1).

## Operations and complexity

Standard amortized bounds:

| Structure / operation | Amortized | Worst single |
| --- | --- | --- |
| dynamic-array append (doubling) | O(1) | O(n) |
| binary counter increment | O(1) | O(log n) |
| stack with multipop, per operation | O(1) | O(n) |
| union-find with path compression and union by rank | O(alpha(n)) | O(log n) |

## Implementation

It is a proof technique, but the bounds can be checked by counting real work:

```python
"""Counts the real cost of two structures to confirm their amortized bounds."""


def copies_during_appends(count, grow):
    """Return the items copied by count appends when a full block grows with grow(capacity)."""
    capacity, copies = 1, 0
    for size in range(count):
        if size == capacity:
            copies += size
            capacity = grow(capacity)
    return copies


def flips_during_counting(limit):
    """Return the bits changed by a binary counter that counts from 0 to limit."""
    return sum((number ^ (number + 1)).bit_count() for number in range(limit))


assert copies_during_appends(100_000, lambda capacity: 2 * capacity) < 2 * 100_000
assert copies_during_appends(10_000, lambda capacity: capacity + 10) > 400 * 10_000  # quadratic
assert flips_during_counting(100_000) < 2 * 100_000
```

To prove such a bound with a potential, pick one that grows during cheap steps and drops by about the cost of each expensive step.

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>

/* Counts the item copies during count appends when a full array grows to twice its size. */
long copies_when_doubling(long count) {
    long copies = 0;
    for (long size = 0, capacity = 1; size < count; size++) {
        if (size < capacity) continue;
        copies += size;
        capacity *= 2;
    }
    return copies;
}

/* The same, when the array grows by one fixed step. */
long copies_with_fixed_step(long count, long step) {
    long copies = 0;
    for (long size = 0, capacity = step; size < count; size++) {
        if (size < capacity) continue;
        copies += size;
        capacity += step;
    }
    return copies;
}

int main(void) {
    assert(copies_when_doubling(1000) == 1023);            /* below 2n: O(1) per append */
    assert(copies_with_fixed_step(1000, 10) == 49500);     /* about n * n / 20: O(n) per append */
    return 0;
}
```

### C++

```cpp
#include <cassert>
#include <vector>

/// A queue made of two stacks: each item moves at most once, so dequeue is amortized O(1).
class TwoStackQueue {
public:
    void enqueue(int value) { incoming_.push_back(value); }

    /// Removes and returns the oldest item; the queue must not be empty.
    int dequeue() {
        if (outgoing_.empty()) {
            moves_ += incoming_.size();
            outgoing_.assign(incoming_.rbegin(), incoming_.rend());
            incoming_.clear();
        }
        int oldest = outgoing_.back();
        outgoing_.pop_back();
        return oldest;
    }

    std::size_t moves() const { return moves_; }

private:
    std::vector<int> incoming_, outgoing_;
    std::size_t moves_ = 0;
};

int main() {
    TwoStackQueue queue;
    for (int value = 0; value < 1000; ++value) queue.enqueue(value);
    for (int value = 0; value < 1000; ++value) assert(queue.dequeue() == value);
    assert(queue.moves() == 1000);  // one dequeue cost 1000 moves, all others none
}
```

### C# (.NET)

```csharp
using static Algorithms;

Check(FlipsDuringCounting(1024) == 2047); // below 2n, although one step can flip 11 bits
Check(CopiesDuringAppends(1000, capacity => 2 * capacity) == 1023);
Check(CopiesDuringAppends(1000, capacity => capacity + 1) == 499500);

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}

static class Algorithms
{
    // Counts the bit changes while a binary counter runs from 0 to limit.
    public static long FlipsDuringCounting(int limit)
    {
        long flips = 0;
        for (var number = 0; number < limit; number++)
            flips += System.Numerics.BitOperations.PopCount((uint)(number ^ (number + 1)));
        return flips;
    }

    // Counts the item copies during count appends; grow turns a full capacity into the next one.
    public static long CopiesDuringAppends(int count, Func<int, int> grow)
    {
        long copies = 0;
        var capacity = 1;
        for (var size = 0; size < count; size++)
        {
            if (size < capacity) continue;
            copies += size;
            capacity = grow(capacity);
        }
        return copies;
    }
}
```

### Go

```go
package main

import "math/bits"

// copiesDuringAppends counts item copies; grow turns a full capacity into the next one.
func copiesDuringAppends(count int, grow func(int) int) int {
	copies, capacity := 0, 1
	for size := range count {
		if size == capacity {
			copies += size
			capacity = grow(capacity)
		}
	}
	return copies
}

// flipsDuringCounting counts the bit changes while a counter runs from 0 to limit.
func flipsDuringCounting(limit int) int {
	flips := 0
	for number := range limit {
		flips += bits.OnesCount(uint(number ^ (number + 1)))
	}
	return flips
}

// check panics when a condition does not hold.
func check(condition bool) {
	if !condition {
		panic("check failed")
	}
}

func main() {
	double := func(capacity int) int { return 2 * capacity }
	addOne := func(capacity int) int { return capacity + 1 }
	check(copiesDuringAppends(1000, double) == 1023)
	check(copiesDuringAppends(1000, addOne) == 499500)
	check(flipsDuringCounting(1024) == 2047)
}
```

### Java

```java
public class Main {
    /** Counts the item copies during count appends; grow turns a full capacity into the next one. */
    static long copiesDuringAppends(int count, java.util.function.IntUnaryOperator grow) {
        long copies = 0;
        int capacity = 1;
        for (int size = 0; size < count; size++) {
            if (size < capacity) continue;
            copies += size;
            capacity = grow.applyAsInt(capacity);
        }
        return copies;
    }

    /** Counts the bit changes while a binary counter runs from 0 to limit. */
    static long flipsDuringCounting(int limit) {
        long flips = 0;
        for (int number = 0; number < limit; number++) flips += Integer.bitCount(number ^ (number + 1));
        return flips;
    }

    /** Throws when a condition does not hold. */
    static void check(boolean condition) {
        if (!condition) throw new AssertionError("check failed");
    }

    public static void main(String[] args) {
        check(copiesDuringAppends(1000, capacity -> 2 * capacity) == 1023);
        check(copiesDuringAppends(1000, capacity -> capacity + 1) == 499500);
        check(flipsDuringCounting(1024) == 2047);
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';

/** Counts the item copies during count appends; grow turns a full capacity into the next one. */
function copiesDuringAppends(count, grow) {
  let copies = 0;
  let capacity = 1;
  for (let size = 0; size < count; size += 1) {
    if (size < capacity) continue;
    copies += size;
    capacity = grow(capacity);
  }
  return copies;
}

assert.equal(copiesDuringAppends(1000, (capacity) => 2 * capacity), 1023); // O(1) per append
assert.equal(copiesDuringAppends(1000, (capacity) => capacity + 1), 499500); // O(n) per append
```

### Rust

```rust
/// Counts the item copies during count appends; grow turns a full capacity into the next one.
fn copies_during_appends(count: u64, grow: impl Fn(u64) -> u64) -> u64 {
    let (mut copies, mut capacity) = (0, 1);
    for size in 0..count {
        if size == capacity {
            copies += size;
            capacity = grow(capacity);
        }
    }
    copies
}

/// Counts the bit changes while a binary counter runs from 0 to limit.
fn flips_during_counting(limit: u32) -> u32 {
    (0..limit).map(|number| (number ^ (number + 1)).count_ones()).sum()
}

fn main() {
    assert_eq!(copies_during_appends(1000, |capacity| 2 * capacity), 1023);
    assert_eq!(copies_during_appends(1000, |capacity| capacity + 1), 499500);
    assert_eq!(flips_during_counting(1024), 2047);
}
```

## Variants

Aggregate, accounting and potential methods (above). Self-adjusting structures such as splay trees are analysed with the potential method.

## When to use / signals in a problem

- A loop looks like O(n^2) but each element enters and leaves a structure at most once (monotonic stack or deque, two pointers): the total is O(n).
- Rebuilds or resizes that happen geometrically less often.

## Pitfalls

- Amortized O(1) is not worst-case O(1): one operation can still be slow, which matters for latency-critical code.
- Amortized is not average case: no randomness is involved.
- A potential that can go negative breaks the proof.
- Shrinking a dynamic array at half full breaks the bound (push/pop at the boundary resizes every time); shrink at a quarter.

## Notes

Created as a link target from the arrays session on 2026-11-24. Only the dynamic-array example was explored; the other table rows are standard textbook results not worked through yet.
