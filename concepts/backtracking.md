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
