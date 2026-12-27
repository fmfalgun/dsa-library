---
slug: dynamic-programming
kind: concept
title: Dynamic programming
summary: Solve a problem by combining answers to overlapping subproblems, each computed once.
type: paradigm
aliases: [dp]
related: [greedy]
tags: [dynamic-programming, recursion]
status: draft
show_on: [portfolio]
created: 2026-11-18
updated: 2026-12-27
---

## Intuition

If a problem splits into subproblems that repeat, store each answer the first time and reuse it. Time drops from exponential to the number of distinct subproblems times the work per subproblem.

## How it works

Two properties must hold:

- **Optimal substructure**: a best solution is built from best solutions of smaller parts.
- **Overlapping subproblems**: the same small parts are needed again and again. Without this, plain divide and conquer is enough.

**Steps**

1. Define the state in one sentence, such as "`best[i]` is the most money from the first i houses".
2. Write the transition: how the state follows from smaller ones. Usually ask what the last choice was.
3. Set the base cases.
4. Choose an order in which the smaller states are ready first.
5. Read off the answer, which is not always the last cell.

**Worked example: house robber.** Take the most money without robbing two neighbours. For house i, either skip it and keep `best[i-1]`, or rob it and add `best[i-2]`:

| House | none | 2 | 7 | 9 | 3 | 1 |
| --- | --- | --- | --- | --- | --- | --- |
| best so far | 0 | 2 | 7 | 11 | 11 | 12 |

**Two directions**

| | Top-down (memoisation) | Bottom-up (table) |
| --- | --- | --- |
| form | recursion with a cache | loops |
| computes | only the states it needs | all states |
| order | found automatically | you must choose it |
| risks | recursion depth | a wrong order |
| saving memory | hard | easy, keep only the last rows |

## Operations and complexity

Time = number of states * work per state. Space = number of states, often reduced to one or two rows.

| Pattern | State | Typical time |
| --- | --- | --- |
| linear | position i | O(n) or O(n^2) |
| two sequences | i and j | O(n * m) |
| knapsack | item and capacity | O(n * W) |
| interval | start and end | O(n^3) |
| grid | row and column | O(rows * columns) |
| tree | vertex, plus a few options | O(n) |
| bitmask | set of used items | O(n * 2^n) or O(n^2 * 2^n) |
| digit | position and a few flags | O(digits * flags * 10) |

## Implementation

The same problem in three forms, then a grid example:

```python
"""House robber top-down, bottom-up and in O(1) space, and paths in a grid."""

from functools import cache


def rob_top_down(money):
    """Return the most money without taking two neighbours, by cached recursion."""

    @cache
    def best(count):
        """Return the most money from the first count houses."""
        if count <= 0:
            return 0
        return max(best(count - 1), best(count - 2) + money[count - 1])

    return best(len(money))


def rob_bottom_up(money):
    """Return the same answer by filling a table from left to right."""
    best = [0] * (len(money) + 1)
    for count, amount in enumerate(money, start=1):
        two_back = best[count - 2] if count >= 2 else 0
        best[count] = max(best[count - 1], two_back + amount)
    return best[-1]


def rob_small(money):
    """Return the same answer, keeping only the last two states."""
    two_back = one_back = 0
    for amount in money:
        two_back, one_back = one_back, max(one_back, two_back + amount)
    return one_back


def cheapest_path(grid):
    """Return the lowest total from top left to bottom right, moving right or down."""
    totals = [0] + [float("inf")] * (len(grid[0]) - 1)
    for row in grid:
        totals[0] += row[0]
        for column in range(1, len(row)):
            totals[column] = min(totals[column], totals[column - 1]) + row[column]
    return totals[-1]


houses = [2, 7, 9, 3, 1]
assert rob_top_down(houses) == rob_bottom_up(houses) == rob_small(houses) == 12
assert rob_small([]) == 0
assert cheapest_path([[1, 3, 1], [1, 5, 1], [4, 2, 1]]) == 7
```

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>
#include <stddef.h>

/* Returns the most money from houses in a row when no two neighbours may be robbed. */
int rob(const int *money, size_t count) {
    int before = 0, best = 0; /* best totals without and with the latest house in reach */
    for (size_t index = 0; index < count; index++) {
        int with_house = before + money[index];
        before = best;
        if (with_house > best) best = with_house;
    }
    return best;
}

int main(void) {
    int money[] = {2, 7, 9, 3, 1};
    assert(rob(money, 5) == 12 && rob(money, 1) == 2 && rob(money, 0) == 0);
    return 0;
}
```

### C++

```cpp
#include <algorithm>
#include <cassert>
#include <limits>
#include <unordered_map>
#include <vector>

/// Top-down: the most money from the first count houses, remembering each answer.
int rob(const std::vector<int>& money, std::size_t count, std::unordered_map<std::size_t, int>& known) {
    if (count == 0) return 0;
    if (count == 1) return money[0];
    if (auto found = known.find(count); found != known.end()) return found->second;
    int best = std::max(rob(money, count - 1, known), rob(money, count - 2, known) + money[count - 1]);
    return known[count] = best;
}

/// Bottom-up: the cheapest way from the top left to the bottom right, moving right or down.
int cheapest_path(std::vector<std::vector<int>> cost) {
    for (std::size_t row = 0; row < cost.size(); ++row)
        for (std::size_t column = 0; column < cost[row].size(); ++column) {
            if (row == 0 && column == 0) continue;
            int above = row > 0 ? cost[row - 1][column] : std::numeric_limits<int>::max();
            int left = column > 0 ? cost[row][column - 1] : std::numeric_limits<int>::max();
            cost[row][column] += std::min(above, left);
        }
    return cost.back().back();
}

int main() {
    std::unordered_map<std::size_t, int> known;
    assert(rob({2, 7, 9, 3, 1}, 5, known) == 12);
    assert(cheapest_path({{1, 3, 1}, {1, 5, 1}, {4, 2, 1}}) == 7);
}
```

### C# (.NET)

```csharp
using static Algorithms;

Check(Rob([2, 7, 9, 3, 1]) == 12 && Rob([]) == 0);
Check(CheapestPath([[1, 3, 1], [1, 5, 1], [4, 2, 1]]) == 7);

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}

static class Algorithms
{
    // Returns the most money from houses in a row when no two neighbours may be robbed.
    public static int Rob(int[] money)
    {
        int before = 0, best = 0;
        foreach (var amount in money) (before, best) = (best, Math.Max(best, before + amount));
        return best;
    }

    // Returns the cheapest way from the top left to the bottom right, moving right or down.
    public static int CheapestPath(int[][] cost)
    {
        var row = Enumerable.Repeat(int.MaxValue, cost[0].Length).ToArray();
        row[0] = 0;
        foreach (var line in cost)
            for (var column = 0; column < row.Length; column++)
                row[column] = line[column] + (column == 0 ? row[0] : Math.Min(row[column], row[column - 1]));
        return row[^1];
    }
}
```

### Go

```go
package main

// robTopDown remembers the answer for each number of houses.
func robTopDown(money []int) int {
	known := map[int]int{}
	var best func(count int) int
	best = func(count int) int {
		if count <= 0 {
			return 0
		}
		if _, done := known[count]; !done {
			known[count] = max(best(count-1), best(count-2)+money[count-1])
		}
		return known[count]
	}
	return best(len(money))
}

// robBottomUp needs only the last two answers.
func robBottomUp(money []int) int {
	before, best := 0, 0
	for _, amount := range money {
		before, best = best, max(best, before+amount)
	}
	return best
}

// check panics when a condition does not hold.
func check(condition bool) {
	if !condition {
		panic("check failed")
	}
}

func main() {
	money := []int{2, 7, 9, 3, 1}
	check(robTopDown(money) == 12 && robBottomUp(money) == 12)
	check(robTopDown(nil) == 0 && robBottomUp(nil) == 0)
}
```

### Java

```java
public class Main {
    /** Returns the most money from houses in a row when no two neighbours may be robbed. */
    static int rob(int[] money) {
        int[] best = new int[money.length + 2]; // best[i + 2]: answer for the houses 0..i
        for (int house = 0; house < money.length; house++) {
            best[house + 2] = Math.max(best[house + 1], best[house] + money[house]);
        }
        return best[money.length + 1];
    }

    /** Throws when a condition does not hold. */
    static void check(boolean condition) {
        if (!condition) throw new AssertionError("check failed");
    }

    public static void main(String[] args) {
        check(rob(new int[] {2, 7, 9, 3, 1}) == 12);
        check(rob(new int[] {5}) == 5 && rob(new int[0]) == 0);
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';

/** Returns a function that remembers the results of a one-argument function. */
function memoize(compute) {
  const known = new Map();
  return (key) => {
    if (!known.has(key)) known.set(key, compute(key));
    return known.get(key);
  };
}

/** Returns the most money from houses in a row when no two neighbours may be robbed. */
function rob(money) {
  const best = memoize((count) => (count <= 0 ? 0 : Math.max(best(count - 1), best(count - 2) + money[count - 1])));
  return best(money.length);
}

assert.equal(rob([2, 7, 9, 3, 1]), 12);
assert.equal(rob([]), 0);
assert.equal(rob(new Array(100).fill(1)), 50); // hopeless without remembering
```

### Rust

```rust
/// Returns the most money from houses in a row when no two neighbours may be robbed.
fn rob(money: &[u32]) -> u32 {
    let (mut before, mut best) = (0, 0);
    for amount in money {
        (before, best) = (best, best.max(before + amount));
    }
    best
}

fn main() {
    assert_eq!(rob(&[2, 7, 9, 3, 1]), 12);
    assert_eq!(rob(&[]), 0);
}
```

## Variants

- **Optimise, count or decide**: use min or max, a sum, or true and false. The structure stays the same.
- **Interval DP**: try every split of a range. See matrix-chain-multiplication.
- **Tree DP**: compute children before their parent.
- **Bitmask DP**: the travelling salesman problem in O(n^2 * 2^n).
- **Digit DP**: count numbers up to N with some property.
- **State machine DP**: a few modes per position, such as holding a stock or not.
- **Faster transitions**: monotonic deque, prefix sums, binary search, or convex hull trick.

## When to use / signals in a problem

- "Most", "least", "how many ways" or "is it possible", with a choice at each step.
- Greedy has a counter-example.
- A recursive solution calls itself with the same arguments many times.
- The limits suggest a table: n up to 5,000 for two dimensions, up to 500 for three.
- If every solution must be listed, use backtracking.

## Pitfalls

- A state that leaves out something the future depends on. The answers then look plausible but are wrong.
- Reading a state before it is ready.
- Overwriting a value that is still needed when saving space.
- Wrong base cases, such as 0 where "impossible" is meant.
- Mutable arguments cannot be cached in Python. Pass indices or tuples.
- Assuming optimal substructure. The longest path without repeated vertices in a general graph does not have it.

## Notes

A DP is a shortest path, longest path or path count in a directed acyclic graph: states are vertices and choices are edges. The order of evaluation is a topological order. If the dependencies contain a cycle, the state is not well defined yet.

To recover the choices and not only the value, store which option won in each state, or walk back through the table.
