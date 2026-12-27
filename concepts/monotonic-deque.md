---
slug: monotonic-deque
kind: concept
title: Monotonic deque
summary: A double-ended queue kept sorted so the front always holds the window's maximum or minimum.
type: data-structure
aliases: [monotone queue]
prerequisites: [arrays]
complexity:
  push: {time: "O(1) amortized", space: "O(k)"}
  query-front: {time: "O(1)", space: "O(1)"}
tags: [arrays, stacks-queues, sliding-window]
status: draft
show_on: [portfolio]
created: 2026-11-18
updated: 2026-12-27
---

## Intuition

If a newer element is at least as large as an older one, the older one can never be the maximum of any window that still contains the newer one, because the newer one leaves later. So drop the older element for good.

## How it works

Store indices, not values. For a maximum deque: before pushing index `i`, pop from the back while `a[back] <= a[i]`; push `i`; pop from the front while the front index has left the window. The front is the maximum.

## Operations and complexity

Each index is pushed once and popped once, so n operations cost O(n) in total: amortized O(1) each. Space is at most the window size k.

## Implementation

```python
"""Window maximums with a monotonic deque."""

from collections import deque


def window_maximums(values, size):
    """Return the maximum of every window of size neighbouring values."""
    candidates = deque()  # indices; their values decrease from front to back
    maximums = []
    for index, value in enumerate(values):
        while candidates and values[candidates[-1]] <= value:
            candidates.pop()
        candidates.append(index)
        if candidates[0] <= index - size:
            candidates.popleft()
        if index >= size - 1:
            maximums.append(values[candidates[0]])
    return maximums


assert window_maximums([1, 3, -1, -3, 5, 3, 6, 7], 3) == [3, 3, 5, 5, 6, 7]
assert window_maximums([4, 2], 1) == [4, 2]
```

At most one index expires per step, because the window moves by one, so an `if` is enough for the front.

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>

enum { MAX_COUNT = 100 };

/* Writes the maximum of every window of size values; returns the number of windows. */
int window_maximums(const int *values, int count, int size, int *maximums) {
    int candidates[MAX_COUNT], front = 0, rear = 0, windows = 0; /* positions, values falling */
    for (int index = 0; index < count; index++) {
        while (rear > front && values[candidates[rear - 1]] <= values[index]) rear--; /* never needed again */
        candidates[rear++] = index;
        if (candidates[front] <= index - size) front++; /* left the window */
        if (index >= size - 1) maximums[windows++] = values[candidates[front]];
    }
    return windows;
}

int main(void) {
    int values[] = {1, 3, -1, -3, 5, 3, 6, 7}, expected[] = {3, 3, 5, 5, 6, 7}, maximums[8];
    assert(window_maximums(values, 8, 3, maximums) == 6);
    for (int index = 0; index < 6; index++) assert(maximums[index] == expected[index]);
    return 0;
}
```

### C++

```cpp
#include <cassert>
#include <deque>
#include <vector>

/// Returns the maximum of every window of size values.
std::vector<int> window_maximums(const std::vector<int>& values, int size) {
    std::vector<int> maximums;
    std::deque<int> candidates;  // positions; their values fall from front to back
    for (int index = 0; index < static_cast<int>(values.size()); ++index) {
        while (!candidates.empty() && values[candidates.back()] <= values[index]) candidates.pop_back();
        candidates.push_back(index);
        if (candidates.front() <= index - size) candidates.pop_front();  // left the window
        if (index >= size - 1) maximums.push_back(values[candidates.front()]);
    }
    return maximums;
}

int main() {
    assert((window_maximums({1, 3, -1, -3, 5, 3, 6, 7}, 3) == std::vector{3, 3, 5, 5, 6, 7}));
    assert(window_maximums({1, 2}, 3).empty());
}
```

### C# (.NET)

```csharp
using static Algorithms;

Check(WindowMaximums([1, 3, -1, -3, 5, 3, 6, 7], 3).SequenceEqual([3, 3, 5, 5, 6, 7]));
Check(WindowMaximums([1, 2], 3).Count == 0);

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}

static class Algorithms
{
    // Returns the maximum of every window of size values.
    public static List<int> WindowMaximums(int[] values, int size)
    {
        var maximums = new List<int>();
        var candidates = new LinkedList<int>(); // positions; their values fall from first to last
        for (var index = 0; index < values.Length; index++)
        {
            while (candidates.Last is { } last && values[last.Value] <= values[index]) candidates.RemoveLast();
            candidates.AddLast(index);
            if (candidates.First!.Value <= index - size) candidates.RemoveFirst(); // left the window
            if (index >= size - 1) maximums.Add(values[candidates.First!.Value]);
        }
        return maximums;
    }
}
```

### Go

```go
package main

import "slices"

// windowMaximums returns the maximum of every window of size values.
func windowMaximums(values []int, size int) []int {
	var maximums, candidates []int // candidates: positions whose values fall
	for index, value := range values {
		for len(candidates) > 0 && values[candidates[len(candidates)-1]] <= value {
			candidates = candidates[:len(candidates)-1]
		}
		candidates = append(candidates, index)
		if candidates[0] <= index-size { // left the window
			candidates = candidates[1:]
		}
		if index >= size-1 {
			maximums = append(maximums, values[candidates[0]])
		}
	}
	return maximums
}

// check panics when a condition does not hold.
func check(condition bool) {
	if !condition {
		panic("check failed")
	}
}

func main() {
	maximums := windowMaximums([]int{1, 3, -1, -3, 5, 3, 6, 7}, 3)
	check(slices.Equal(maximums, []int{3, 3, 5, 5, 6, 7}))
}
```

### Java

```java
import java.util.*;

public class Main {
    /** Returns the maximum of every window of size values. */
    static List<Integer> windowMaximums(int[] values, int size) {
        List<Integer> maximums = new ArrayList<>();
        Deque<Integer> candidates = new ArrayDeque<>(); // positions; their values fall
        for (int index = 0; index < values.length; index++) {
            while (!candidates.isEmpty() && values[candidates.peekLast()] <= values[index]) candidates.removeLast();
            candidates.addLast(index);
            if (candidates.peekFirst() <= index - size) candidates.removeFirst(); // left the window
            if (index >= size - 1) maximums.add(values[candidates.peekFirst()]);
        }
        return maximums;
    }

    /** Throws when a condition does not hold. */
    static void check(boolean condition) {
        if (!condition) throw new AssertionError("check failed");
    }

    public static void main(String[] args) {
        check(windowMaximums(new int[] {1, 3, -1, -3, 5, 3, 6, 7}, 3).equals(List.of(3, 3, 5, 5, 6, 7)));
        check(windowMaximums(new int[] {1, 2}, 3).isEmpty());
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';

/** Returns the maximum of every window of size values. */
function windowMaximums(values, size) {
  const maximums = [];
  const candidates = []; // positions; their values fall
  let front = 0; // shift() may cost O(n), so the front only moves
  for (const [index, value] of values.entries()) {
    while (candidates.length > front && values[candidates.at(-1)] <= value) candidates.pop();
    candidates.push(index);
    if (candidates[front] <= index - size) front += 1; // left the window
    if (index >= size - 1) maximums.push(values[candidates[front]]);
  }
  return maximums;
}

assert.deepEqual(windowMaximums([1, 3, -1, -3, 5, 3, 6, 7], 3), [3, 3, 5, 5, 6, 7]);
assert.deepEqual(windowMaximums([1, 2], 3), []);
```

### Rust

```rust
use std::collections::VecDeque;

/// Returns the maximum of every window of size values.
fn window_maximums(values: &[i32], size: usize) -> Vec<i32> {
    let mut maximums = Vec::new();
    let mut candidates: VecDeque<usize> = VecDeque::new(); // positions; their values fall
    for (index, &value) in values.iter().enumerate() {
        while candidates.back().is_some_and(|&last| values[last] <= value) {
            candidates.pop_back();
        }
        candidates.push_back(index);
        if candidates[0] + size <= index {
            candidates.pop_front(); // left the window
        }
        if index + 1 >= size {
            maximums.push(values[candidates[0]]);
        }
    }
    maximums
}

fn main() {
    assert_eq!(window_maximums(&[1, 3, -1, -3, 5, 3, 6, 7], 3), [3, 3, 5, 5, 6, 7]);
    assert_eq!(window_maximums(&[1, 2], 3), []);
}
```

## Variants

Use `>=` and the opposite comparison for a minimum deque; the same shape with a stack (no front removal) is the monotonic stack.

## When to use / signals in a problem

A moving window and a query for its maximum or minimum, or any DP transition of the form `max over the last k states`.

## Pitfalls

- Storing values loses the index you need for expiry.
- Mixing `<` and `<=` changes how ties are handled; both work for the maximum but pick one and be consistent.

## Notes

Used by `sliding-window` when the summary is not invertible.
