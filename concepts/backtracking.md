---
slug: backtracking
kind: concept
title: Backtracking
summary: Builds a solution one choice at a time and undoes the last choice as soon as it cannot lead to a valid answer.
type: technique
aliases: [exhaustive search with pruning]
complexity:
  subsets: {time: "O(n * 2^n)", space: "O(n)"}
  permutations: {time: "O(n * n!)", space: "O(n)"}
  n-queens: {time: "O(n!)", space: "O(n)"}
prerequisites: [recursion, depth-first-search]
tags: [backtracking, recursion, combinatorics]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

Solving a Sudoku with a pencil: write a number that fits and go on. When a cell has no number left, erase the last one and try the next. You never continue from a position that is already wrong.

## How it works

It is a depth-first search over partial solutions:

```text
search(partial):
    if partial is complete: record it, return
    for each choice that is allowed now:
        make the choice
        search(partial)
        undo the choice
```

**Pruning** is what makes it usable. Reject a partial solution as early as possible, and everything below it is skipped.

**4 queens**, one per row, storing the column for each row:

| Step | Columns chosen | Result |
| --- | --- | --- |
| 1 | 0, 2 | row 2 has no safe column, go back |
| 2 | 0, 3, 1 | row 3 has no safe column, go back |
| 3 | 1, 3, 0, 2 | solution |

Of 256 ways to place one queen in each row, only a few are looked at.

## Operations and complexity

Time is roughly the number of nodes in the search tree times the work per node.

| Problem | Solutions or leaves | Time |
| --- | --- | --- |
| subsets of n items | 2^n | O(n * 2^n), including copying |
| permutations | n! | O(n * n!) |
| combinations of k from n | C(n, k) | O(k * C(n, k)) |
| n queens | at most n! placements | O(n!) as an upper bound |

Extra space is the depth of the recursion, usually O(n), without the stored answers.

## Implementation

```python
"""Backtracking: subsets, unique permutations and n queens."""


def subsets(items):
    """Return every subset of items."""
    found, chosen = [], []

    def extend(start):
        """Record the current subset, then add each later item in turn."""
        found.append(chosen.copy())
        for index in range(start, len(items)):
            chosen.append(items[index])
            extend(index + 1)
            chosen.pop()

    extend(0)
    return found


def permutations(items):
    """Return every different ordering of items, which may contain duplicates."""
    ordered = sorted(items)
    found, chosen, used = [], [], [False] * len(ordered)

    def extend():
        """Place each unused item next, skipping repeats of an equal item."""
        if len(chosen) == len(ordered):
            found.append(chosen.copy())
            return
        for index, item in enumerate(ordered):
            repeats = index > 0 and item == ordered[index - 1] and not used[index - 1]
            if used[index] or repeats:
                continue
            used[index] = True
            chosen.append(item)
            extend()
            chosen.pop()
            used[index] = False

    extend()
    return found


def queens(size):
    """Return every placement of size queens as a list of columns, one per row."""
    found, columns = [], []
    taken = set()  # columns and both kinds of diagonal that are under attack

    def place(row):
        """Try every safe column in this row."""
        if row == size:
            found.append(columns.copy())
            return
        for column in range(size):
            attacks = {("column", column), ("down", row - column), ("up", row + column)}
            if taken & attacks:
                continue
            taken.update(attacks)
            columns.append(column)
            place(row + 1)
            columns.pop()
            taken.difference_update(attacks)

    place(0)
    return found


assert subsets([1, 2, 3]) == [[], [1], [1, 2], [1, 2, 3], [1, 3], [2], [2, 3], [3]]
assert permutations([1, 1, 2]) == [[1, 1, 2], [1, 2, 1], [2, 1, 1]]
assert queens(4) == [[1, 3, 0, 2], [2, 0, 3, 1]]
assert len(queens(6)) == 4 and len(queens(8)) == 92
```

Python's `itertools` has `combinations` and `permutations` when no pruning is needed.

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>

/* Counts the ways to place queens from row on; the bit masks mark attacked columns. */
static int place(int size, int row, unsigned columns, unsigned falling, unsigned rising) {
    if (row == size) return 1;
    int solutions = 0;
    for (int column = 0; column < size; column++) {
        unsigned bit = 1u << column;
        if ((columns | falling | rising) & bit) continue;
        /* The masks are passed by value, so nothing has to be undone. */
        solutions += place(size, row + 1, columns | bit, (falling | bit) << 1, (rising | bit) >> 1);
    }
    return solutions;
}

/* Returns in how many ways size queens fit on the board without attacking each other. */
int count_queens(int size) { return place(size, 0, 0, 0, 0); }

int main(void) {
    assert(count_queens(4) == 2 && count_queens(8) == 92 && count_queens(3) == 0);
    return 0;
}
```

### C++

```cpp
#include <cassert>
#include <vector>

/// Adds every subset of items[start..] joined to chosen.
void extend(const std::vector<int>& items, std::size_t start, std::vector<int>& chosen,
            std::vector<std::vector<int>>& found) {
    found.push_back(chosen);
    for (std::size_t index = start; index < items.size(); ++index) {
        chosen.push_back(items[index]);           // choose
        extend(items, index + 1, chosen, found);  // explore
        chosen.pop_back();                        // undo
    }
}

/// Returns all subsets of items.
std::vector<std::vector<int>> subsets(const std::vector<int>& items) {
    std::vector<std::vector<int>> found;
    std::vector<int> chosen;
    extend(items, 0, chosen, found);
    return found;
}

int main() {
    auto found = subsets({1, 2, 3});
    assert(found.size() == 8);
    assert((found[2] == std::vector{1, 2}) && (found[3] == std::vector{1, 2, 3}));
}
```

### C# (.NET)

```csharp
using static Algorithms;

var found = Permutations([1, 2, 3]).Select(order => string.Join("", order));
Check(found.SequenceEqual(["123", "132", "213", "231", "312", "321"]));

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}

static class Algorithms
{
    // Yields every order of items.
    public static IEnumerable<int[]> Permutations(int[] items)
    {
        var used = new bool[items.Length];
        var chosen = new Stack<int>();

        // Yields all ways to complete the chosen items.
        IEnumerable<int[]> Extend()
        {
            if (chosen.Count == items.Length) yield return chosen.Reverse().ToArray();
            for (var index = 0; index < items.Length; index++)
            {
                if (used[index]) continue;
                used[index] = true; // choose
                chosen.Push(items[index]);
                foreach (var complete in Extend()) yield return complete; // explore
                chosen.Pop(); // undo
                used[index] = false;
            }
        }

        return Extend();
    }
}
```

### Go

```go
package main

import "slices"

// subsets returns all subsets of items.
func subsets(items []int) [][]int {
	var found [][]int
	var chosen []int
	var extend func(start int)
	extend = func(start int) {
		found = append(found, slices.Clone(chosen)) // without Clone, later changes would show
		for index := start; index < len(items); index++ {
			chosen = append(chosen, items[index]) // choose
			extend(index + 1)                     // explore
			chosen = chosen[:len(chosen)-1]       // undo
		}
	}
	extend(0)
	return found
}

// check panics when a condition does not hold.
func check(condition bool) {
	if !condition {
		panic("check failed")
	}
}

func main() {
	found := subsets([]int{1, 2, 3})
	check(len(found) == 8 && slices.Equal(found[2], []int{1, 2}) && slices.Equal(found[7], []int{3}))
}
```

### Java

```java
import java.util.*;

public class Main {
    /** Adds to found every order that starts with chosen. */
    private static void extend(List<Integer> items, List<Integer> chosen, List<List<Integer>> found) {
        if (chosen.size() == items.size()) {
            found.add(List.copyOf(chosen));
            return;
        }
        for (Integer item : items) {
            if (chosen.contains(item)) continue;
            chosen.add(item);              // choose
            extend(items, chosen, found);  // explore
            chosen.removeLast();           // undo
        }
    }

    /** Returns every order of the distinct items. */
    static List<List<Integer>> permutations(List<Integer> items) {
        List<List<Integer>> found = new ArrayList<>();
        extend(items, new ArrayList<>(), found);
        return found;
    }

    /** Throws when a condition does not hold. */
    static void check(boolean condition) {
        if (!condition) throw new AssertionError("check failed");
    }

    public static void main(String[] args) {
        List<List<Integer>> found = permutations(List.of(1, 2, 3));
        check(found.size() == 6 && found.get(1).equals(List.of(1, 3, 2)));
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';

/** Yields every way to place queens, as the column used in each row. */
function* queens(size, columns = []) {
  const row = columns.length;
  if (row === size) yield [...columns];
  else {
    for (let column = 0; column < size; column += 1) {
      const attacked = columns.some((other, above) => other === column || Math.abs(other - column) === row - above);
      if (attacked) continue; // prune
      columns.push(column); // choose
      yield* queens(size, columns); // explore
      columns.pop(); // undo
    }
  }
}

assert.deepEqual([...queens(4)], [[1, 3, 0, 2], [2, 0, 3, 1]]);
assert.equal([...queens(6)].length, 4);
```

### Rust

```rust
/// Adds every subset of items joined to chosen.
fn extend(items: &[i32], chosen: &mut Vec<i32>, found: &mut Vec<Vec<i32>>) {
    found.push(chosen.clone());
    for (index, &item) in items.iter().enumerate() {
        chosen.push(item); // choose
        extend(&items[index + 1..], chosen, found); // explore
        chosen.pop(); // undo
    }
}

/// Returns all subsets of items.
fn subsets(items: &[i32]) -> Vec<Vec<i32>> {
    let mut found = Vec::new();
    extend(items, &mut Vec::new(), &mut found);
    found
}

fn main() {
    let found = subsets(&[1, 2, 3]);
    assert_eq!(found.len(), 8);
    assert_eq!(found[2], [1, 2]);
}
```

## Variants

- **Find one**: return true as soon as a solution is found, to stop the whole search.
- **Branch and bound**: for optimisation. Skip a branch if even its best possible result cannot beat the best so far.
- **Constraint propagation**: after each choice, remove options that became impossible elsewhere. Strong for Sudoku.
- **Most constrained first**: fill the cell with the fewest options next.
- **Memoisation**: if different choices lead to the same state, store the result. That is dynamic programming.

## When to use / signals in a problem

- "All", "every" or "list" combinations, arrangements or paths.
- Puzzles: Sudoku, n queens, word search, crosswords.
- Small limits: n up to about 20 for subsets and about 10 for permutations.
- If only a count or a best value is needed, look for dynamic programming first.

## Pitfalls

- Storing the working list instead of a copy. All answers then end up empty or identical.
- Forgetting to undo part of a choice, such as the `used` mark.
- Checking validity only at the end, which is plain brute force.
- Duplicates in the input: sort first and skip equal items at the same level.

## Notes

The numbers of solutions for n queens, n = 1 to 8, are 1, 0, 0, 2, 10, 4, 40, 92. The code for combination sum differs by one detail: call `extend(index)` instead of `extend(index + 1)` when an item may be used again.
