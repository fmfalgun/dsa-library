---
slug: monotonic-stack
kind: concept
title: Monotonic stack
summary: A stack kept in sorted order that finds the nearest greater or smaller element for every position in O(n) total.
type: technique
aliases: [monotone stack, next greater element]
complexity:
  whole-scan: {time: "O(n)", space: "O(n)"}
  push: {time: "O(1) amortized", space: "O(1)"}
prerequisites: [stack, amortized-analysis]
related: [monotonic-deque]
tags: [stacks-queues, arrays]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

People of different heights stand in a line and look to the right. Each wants to see the first person taller than them. When a tall person arrives, everyone shorter who was still waiting has found their answer and can leave. Those still waiting are always in order of decreasing height.

## How it works

To find the next greater element, scan from left to right and keep the **indices that still wait for an answer** on a stack. Their values decrease from bottom to top.

For each new value: while it is greater than the value at the top index, that index has found its answer, so pop it. Then push the new index. Whatever is left at the end has no greater element.

For `[2, 1, 5, 3, 4]`:

| Value read | Popped and answered | Values waiting |
| --- | --- | --- |
| 2 | none | 2 |
| 1 | none | 2, 1 |
| 5 | 1 gets 5, 2 gets 5 | 5 |
| 3 | none | 5, 3 |
| 4 | 3 gets 4 | 5, 4 |
| end | 5 and 4 get no answer | |

Result: `[5, 5, none, 4, none]`.

**Which stack for which question?** Scanning from left to right:

| Looking for | Pop while the top is | Values, bottom to top |
| --- | --- | --- |
| next greater | smaller than the new value | not increasing |
| next smaller | larger than the new value | not decreasing |

After popping, the item now at the top is the nearest one to the left that was not popped. So one scan also answers "previous greater or equal" or "previous smaller or equal".

## Operations and complexity

Each index is pushed once and popped at most once. So the whole scan takes at most 2n stack operations: O(n), even though there is a loop inside a loop. Space is O(n).

## Implementation

```python
"""Monotonic stack: next greater element, and the largest rectangle in a histogram."""


def next_greater(values):
    """Return, for each position, the first larger value to its right, or None."""
    answers = [None] * len(values)
    waiting = []  # indices without an answer; their values never increase
    for index, value in enumerate(values):
        while waiting and values[waiting[-1]] < value:
            answers[waiting.pop()] = value
        waiting.append(index)
    return answers


def largest_rectangle(heights):
    """Return the area of the largest rectangle inside a histogram with bars of width 1."""
    best = 0
    rising = []  # indices of bars that can still extend to the right
    for index, height in enumerate([*heights, 0]):  # the final 0 closes every bar
        while rising and heights[rising[-1]] >= height:
            closed_height = heights[rising.pop()]
            left_limit = rising[-1] if rising else -1
            best = max(best, closed_height * (index - left_limit - 1))
        rising.append(index)
    return best


assert next_greater([2, 1, 5, 3, 4]) == [5, 5, None, 4, None]
assert next_greater([3, 3]) == [None, None]
assert largest_rectangle([2, 1, 5, 6, 2, 3]) == 10
assert largest_rectangle([]) == 0 and largest_rectangle([4]) == 4
```

In the histogram, a bar is closed by the first lower bar to its right. The bar below it on the stack is the first lower bar to its left. Together they give the full width.

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>

enum { MAX_COUNT = 100 };

/* Fills answer with the next larger value to the right of each item, or -1. */
void next_greater(const int *values, int count, int *answer) {
    int waiting[MAX_COUNT], size = 0; /* positions without an answer; their values never rise */
    for (int index = 0; index < count; index++) {
        while (size > 0 && values[waiting[size - 1]] < values[index]) answer[waiting[--size]] = values[index];
        waiting[size++] = index;
    }
    while (size > 0) answer[waiting[--size]] = -1;
}

int main(void) {
    int values[] = {2, 1, 2, 4, 3}, expected[] = {4, 2, 4, -1, -1}, answer[5];
    next_greater(values, 5, answer);
    for (int index = 0; index < 5; index++) assert(answer[index] == expected[index]);
    return 0;
}
```

### C++

```cpp
#include <algorithm>
#include <cassert>
#include <vector>

/// Returns the area of the largest rectangle under a histogram.
long long largest_rectangle(std::vector<int> heights) {
    heights.push_back(0);  // forces every bar off the stack at the end
    std::vector<std::size_t> rising;  // positions of bars with increasing heights
    long long largest = 0;
    for (std::size_t index = 0; index < heights.size(); ++index) {
        while (!rising.empty() && heights[rising.back()] >= heights[index]) {
            const long long height = heights[rising.back()];
            rising.pop_back();
            const std::size_t left = rising.empty() ? 0 : rising.back() + 1;
            largest = std::max(largest, height * static_cast<long long>(index - left));
        }
        rising.push_back(index);
    }
    return largest;
}

int main() {
    assert(largest_rectangle({2, 1, 5, 6, 2, 3}) == 10);
    assert(largest_rectangle({2, 2, 2}) == 6 && largest_rectangle({}) == 0);
}
```

### C# (.NET)

```csharp
using static Algorithms;

Check(NextGreater([2, 1, 2, 4, 3]).SequenceEqual([4, 2, 4, null, null]));
Check(NextGreater([]).Length == 0);

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}

static class Algorithms
{
    // Returns the next larger value to the right of each item, or null.
    public static int?[] NextGreater(int[] values)
    {
        var answer = new int?[values.Length];
        var waiting = new Stack<int>(); // positions without an answer; their values never rise
        for (var index = 0; index < values.Length; index++)
        {
            while (waiting.TryPeek(out var top) && values[top] < values[index]) answer[waiting.Pop()] = values[index];
            waiting.Push(index);
        }
        return answer;
    }
}
```

### Go

```go
package main

import "slices"

// daysUntilWarmer returns the wait for a warmer day after each day, or 0.
func daysUntilWarmer(temperatures []int) []int {
	wait := make([]int, len(temperatures))
	var waiting []int // days without an answer; their temperatures never rise
	for day, temperature := range temperatures {
		for len(waiting) > 0 && temperatures[waiting[len(waiting)-1]] < temperature {
			colder := waiting[len(waiting)-1]
			waiting = waiting[:len(waiting)-1]
			wait[colder] = day - colder
		}
		waiting = append(waiting, day)
	}
	return wait
}

// check panics when a condition does not hold.
func check(condition bool) {
	if !condition {
		panic("check failed")
	}
}

func main() {
	wait := daysUntilWarmer([]int{73, 74, 75, 71, 69, 72, 76, 73})
	check(slices.Equal(wait, []int{1, 1, 4, 2, 1, 1, 0, 0}))
}
```

### Java

```java
import java.util.*;

public class Main {
    /** Returns the area of the largest rectangle under a histogram. */
    static int largestRectangle(int[] heights) {
        Deque<Integer> rising = new ArrayDeque<>(); // positions of bars with increasing heights
        int largest = 0;
        for (int index = 0; index <= heights.length; index++) {
            int height = index == heights.length ? 0 : heights[index]; // the final 0 empties the stack
            while (!rising.isEmpty() && heights[rising.peek()] >= height) {
                int top = heights[rising.pop()];
                int left = rising.isEmpty() ? 0 : rising.peek() + 1;
                largest = Math.max(largest, top * (index - left));
            }
            rising.push(index);
        }
        return largest;
    }

    /** Throws when a condition does not hold. */
    static void check(boolean condition) {
        if (!condition) throw new AssertionError("check failed");
    }

    public static void main(String[] args) {
        check(largestRectangle(new int[] {2, 1, 5, 6, 2, 3}) == 10);
        check(largestRectangle(new int[] {2, 2, 2}) == 6 && largestRectangle(new int[0]) == 0);
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';

/** Returns the next larger value to the right of each item, or null. */
function nextGreater(values) {
  const answer = new Array(values.length).fill(null);
  const waiting = []; // positions without an answer; their values never rise
  for (const [index, value] of values.entries()) {
    while (waiting.length > 0 && values[waiting.at(-1)] < value) answer[waiting.pop()] = value;
    waiting.push(index);
  }
  return answer;
}

assert.deepEqual(nextGreater([2, 1, 2, 4, 3]), [4, 2, 4, null, null]);
assert.deepEqual(nextGreater([]), []);
```

### Rust

```rust
/// Returns the next larger value to the right of each item.
fn next_greater(values: &[i32]) -> Vec<Option<i32>> {
    let mut answer = vec![None; values.len()];
    let mut waiting: Vec<usize> = Vec::new(); // positions without an answer; their values never rise
    for (index, &value) in values.iter().enumerate() {
        while let Some(top) = waiting.pop_if(|top| values[*top] < value) {
            answer[top] = Some(value);
        }
        waiting.push(index);
    }
    answer
}

fn main() {
    assert_eq!(next_greater(&[2, 1, 2, 4, 3]), [Some(4), Some(2), Some(4), None, None]);
    assert_eq!(next_greater(&[]), []);
}
```

## Variants

- **Circular array**: scan twice, using `index % n`.
- **Monotonic deque**: also removes from the front, for window maximums.
- **Maximal rectangle in a grid**: a histogram for each row, O(rows * columns).
- **Sum of subarray minimums**: count the subarrays in which each item is the minimum, using the nearest smaller item on both sides.

## When to use / signals in a problem

- "Next", "previous" or "nearest" greater or smaller.
- "How many days until a warmer day", stock span.
- Histogram areas, trapped rain water.
- Removing digits to make the smallest number.

## Pitfalls

- Storing values when you need positions or distances. Store indices.
- `<` or `<=` decides how equal values are treated. In counting problems, use the strict comparison on one side only, or equal items are counted twice.
- Forgetting the items left on the stack at the end.
- Calling it O(n^2) because of the inner loop.

## Notes

A Cartesian tree, which is a tree ordered like a heap by value and in-order by position, can be built with the same scan in O(n).
