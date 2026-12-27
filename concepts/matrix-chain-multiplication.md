---
slug: matrix-chain-multiplication
kind: concept
title: Matrix chain multiplication
summary: Finds the order of multiplying a chain of matrices with the fewest scalar multiplications; the model for interval DP.
type: algorithm
aliases: [interval dp, optimal parenthesization]
complexity:
  best-order: {time: "O(n^3)", space: "O(n^2)"}
prerequisites: [dynamic-programming]
tags: [dynamic-programming, matrices]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

Matrix multiplication gives the same result for (AB)C and A(BC), but the work can be very different. With A 10x30, B 30x5 and C 5x60:

- (AB)C costs 10 * 30 * 5 + 10 * 5 * 60 = 1500 + 3000 = 4500
- A(BC) costs 30 * 5 * 60 + 10 * 30 * 60 = 9000 + 18000 = 27000

This algorithm finds the cheapest brackets before multiplying anything.

## How it works

Multiplying a p x q matrix by a q x r matrix costs p * q * r. For n matrices, let matrix i have size `d[i] x d[i+1]`, counting from 0.

Look at the **last** multiplication. It joins a left part i..k with a right part k+1..j. Both parts must be done in their own best way:

```text
cost[i][i] = 0
cost[i][j] = min over k from i to j-1 of
             cost[i][k] + cost[k+1][j] + d[i] * d[k+1] * d[j+1]
```

Fill the table by length: first all chains of 2 matrices, then 3, and so on. Then the shorter parts are always ready.

For d = `[10, 30, 5, 60]`, matrices A, B, C:

| Chain | Cost | Split |
| --- | --- | --- |
| AB | 1500 | |
| BC | 9000 | |
| ABC | min(0 + 9000 + 18000, 1500 + 0 + 3000) = 4500 | after B |

## Operations and complexity

There are n(n + 1)/2 chains with up to n - 1 splits each: O(n^3) time and O(n^2) space.

Without a table, the number of ways to place brackets is the Catalan number C(2(n-1), n-1) / n, which grows exponentially: 1, 2, 5, 14 for n = 2 to 5.

## Implementation

```python
"""Matrix chain order by interval dynamic programming."""


def best_split(costs, sizes, first, last):
    """Return (cost, split) of the cheapest way to multiply matrices first .. last."""
    return min(
        (costs[first][split] + costs[split + 1][last] + sizes[first] * sizes[split + 1] * sizes[last + 1], split)
        for split in range(first, last)
    )


def matrix_chain(sizes):
    """Return (fewest scalar multiplications, bracketed order).

    Matrix i has sizes[i] rows and sizes[i + 1] columns; matrices are named A, B, C and so on.
    """
    count = len(sizes) - 1
    costs = [[0] * count for _ in range(count)]
    splits = [[0] * count for _ in range(count)]
    for length in range(2, count + 1):
        for first in range(count - length + 1):
            last = first + length - 1
            costs[first][last], splits[first][last] = best_split(costs, sizes, first, last)

    def brackets(first, last):
        """Return the best order for matrices first .. last as text."""
        if first == last:
            return chr(ord("A") + first)
        split = splits[first][last]
        return f"({brackets(first, split)}{brackets(split + 1, last)})"

    return costs[0][count - 1], brackets(0, count - 1)


assert matrix_chain([10, 30, 5, 60]) == (4500, "((AB)C)")
assert matrix_chain([30, 35, 15, 5, 10, 20, 25]) == (15125, "((A(BC))((DE)F))")
assert matrix_chain([4, 7]) == (0, "A")
```

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>
#include <limits.h>

enum { MAX_MATRICES = 50 };

/* Returns the fewest multiplications; matrix i has sizes[i] rows and sizes[i + 1] columns. */
long matrix_chain(const int *sizes, int matrix_count) {
    long cost[MAX_MATRICES][MAX_MATRICES] = {0};
    for (int length = 2; length <= matrix_count; length++) {
        for (int first = 0; first + length <= matrix_count; first++) {
            int last = first + length - 1;
            cost[first][last] = LONG_MAX;
            for (int split = first; split < last; split++) {
                long joined = (long)sizes[first] * sizes[split + 1] * sizes[last + 1];
                long total = cost[first][split] + cost[split + 1][last] + joined;
                if (total < cost[first][last]) cost[first][last] = total;
            }
        }
    }
    return cost[0][matrix_count - 1];
}

int main(void) {
    int three[] = {10, 30, 5, 60}, four[] = {40, 20, 30, 10, 30};
    assert(matrix_chain(three, 3) == 4500 && matrix_chain(four, 4) == 26000);
    assert(matrix_chain(three, 1) == 0);
    return 0;
}
```

### C++

```cpp
#include <algorithm>
#include <cassert>
#include <limits>
#include <vector>

/// Returns the fewest multiplications; matrix i has sizes[i] rows and sizes[i + 1] columns.
long long matrix_chain(const std::vector<long long>& sizes) {
    const std::size_t count = sizes.size() - 1;
    std::vector cost(count, std::vector<long long>(count));
    for (std::size_t length = 2; length <= count; ++length) {
        for (std::size_t first = 0; first + length <= count; ++first) {
            const std::size_t last = first + length - 1;
            cost[first][last] = std::numeric_limits<long long>::max();
            for (std::size_t split = first; split < last; ++split)
                cost[first][last] = std::min(cost[first][last], cost[first][split] + cost[split + 1][last] +
                                                                    sizes[first] * sizes[split + 1] * sizes[last + 1]);
        }
    }
    return cost[0][count - 1];
}

int main() {
    assert(matrix_chain({10, 30, 5, 60}) == 4500);
    assert(matrix_chain({40, 20, 30, 10, 30}) == 26000 && matrix_chain({3, 4}) == 0);
}
```

### C# (.NET)

```csharp
using static Algorithms;

Check(MatrixChain([10, 30, 5, 60]) == 4500);
Check(MatrixChain([40, 20, 30, 10, 30]) == 26000 && MatrixChain([3, 4]) == 0);

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}

static class Algorithms
{
    // Returns the fewest multiplications; matrix i has sizes[i] rows and sizes[i + 1] columns.
    public static long MatrixChain(long[] sizes)
    {
        var known = new Dictionary<(int, int), long>();

        // Returns the cheapest cost of multiplying the matrices first..last.
        long Cost(int first, int last)
        {
            if (first == last) return 0;
            if (known.TryGetValue((first, last), out var cost)) return cost;
            return known[(first, last)] = Enumerable.Range(first, last - first).Min(split =>
                Cost(first, split) + Cost(split + 1, last) + sizes[first] * sizes[split + 1] * sizes[last + 1]);
        }

        return Cost(0, sizes.Length - 2);
    }
}
```

### Go

```go
package main

import "math"

// matrixChain returns the fewest multiplications; matrix i is sizes[i] by sizes[i+1].
func matrixChain(sizes []int) int {
	count := len(sizes) - 1
	cost := make([][]int, count)
	for first := range cost {
		cost[first] = make([]int, count)
	}
	for length := 2; length <= count; length++ {
		for first := 0; first+length <= count; first++ {
			last := first + length - 1
			cost[first][last] = math.MaxInt
			for split := first; split < last; split++ {
				joined := sizes[first] * sizes[split+1] * sizes[last+1]
				cost[first][last] = min(cost[first][last], cost[first][split]+cost[split+1][last]+joined)
			}
		}
	}
	return cost[0][count-1]
}

// check panics when a condition does not hold.
func check(condition bool) {
	if !condition {
		panic("check failed")
	}
}

func main() {
	check(matrixChain([]int{10, 30, 5, 60}) == 4500)
	check(matrixChain([]int{40, 20, 30, 10, 30}) == 26000 && matrixChain([]int{3, 4}) == 0)
}
```

### Java

```java
public class Main {
    /** Returns the fewest multiplications; matrix i has sizes[i] rows and sizes[i + 1] columns. */
    static long matrixChain(int... sizes) {
        int count = sizes.length - 1;
        long[][] cost = new long[count][count];
        for (int length = 2; length <= count; length++) {
            for (int first = 0; first + length <= count; first++) {
                int last = first + length - 1;
                cost[first][last] = Long.MAX_VALUE;
                for (int split = first; split < last; split++) {
                    long joined = (long) sizes[first] * sizes[split + 1] * sizes[last + 1];
                    cost[first][last] = Math.min(cost[first][last], cost[first][split] + cost[split + 1][last] + joined);
                }
            }
        }
        return cost[0][count - 1];
    }

    /** Throws when a condition does not hold. */
    static void check(boolean condition) {
        if (!condition) throw new AssertionError("check failed");
    }

    public static void main(String[] args) {
        check(matrixChain(10, 30, 5, 60) == 4500);
        check(matrixChain(40, 20, 30, 10, 30) == 26000 && matrixChain(3, 4) == 0);
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';

/** Returns the cheapest { cost, order }; matrix i has sizes[i] rows and sizes[i + 1] columns. */
function matrixChain(sizes, first = 0, last = sizes.length - 2, known = new Map()) {
  if (first === last) return { cost: 0, order: `M${first}` };
  const key = `${first},${last}`;
  if (known.has(key)) return known.get(key);
  let best = { cost: Infinity, order: '' };
  for (let split = first; split < last; split += 1) {
    const left = matrixChain(sizes, first, split, known);
    const right = matrixChain(sizes, split + 1, last, known);
    const cost = left.cost + right.cost + sizes[first] * sizes[split + 1] * sizes[last + 1];
    if (cost < best.cost) best = { cost, order: `(${left.order} ${right.order})` };
  }
  known.set(key, best);
  return best;
}

assert.deepEqual(matrixChain([10, 30, 5, 60]), { cost: 4500, order: '((M0 M1) M2)' });
assert.equal(matrixChain([40, 20, 30, 10, 30]).cost, 26000);
```

### Rust

```rust
/// Returns the fewest multiplications; matrix i has sizes[i] rows and sizes[i + 1] columns.
fn matrix_chain(sizes: &[u64]) -> u64 {
    let count = sizes.len() - 1;
    let mut cost = vec![vec![0; count]; count];
    for length in 2..=count {
        for first in 0..=count - length {
            let last = first + length - 1;
            cost[first][last] = (first..last)
                .map(|split| {
                    let joined = sizes[first] * sizes[split + 1] * sizes[last + 1];
                    cost[first][split] + cost[split + 1][last] + joined
                })
                .min()
                .unwrap_or(0);
        }
    }
    cost[0][count - 1]
}

fn main() {
    assert_eq!(matrix_chain(&[10, 30, 5, 60]), 4500);
    assert_eq!(matrix_chain(&[40, 20, 30, 10, 30]), 26000);
}
```

## Variants

The same pattern, "solve every interval by trying every split", solves:

| Problem | Meaning of a split |
| --- | --- |
| burst balloons | the balloon burst last in the interval |
| merging neighbouring piles of stones | the last merge |
| cutting a stick | the first cut in the interval |
| cheapest triangulation of a polygon | the third corner of a triangle |
| optimal binary search tree | the root of the interval |
| parsing a sentence (CYK) | where a grammar rule divides the text |

Some of these can be reduced to O(n^2) with Knuth's optimisation. Matrix chains also have a more complicated O(n log n) algorithm.

## When to use / signals in a problem

- A row of items that are joined or split, where the order changes the cost.
- "Place brackets", "last item removed", "merge neighbours".
- n up to about 400 or 500.

## Pitfalls

- Filling row by row from the top. The shorter intervals below are then not ready. Go by length, or let i run downwards.
- n matrices have n + 1 sizes.
- Greedy choices, such as doing the cheapest product first, are not always best.
- For balloons, thinking about the first one burst. The two sides are independent only when you look at the last one.

## Notes

Exams usually give four matrices. Work through lengths 2, 3 and 4: that is 3 + 2 + 1 = 6 cells and 10 products to compare.
