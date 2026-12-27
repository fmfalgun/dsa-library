---
slug: leetcode-0200-number-of-islands
kind: problem
title: "Number of Islands"
summary: "Count the connected groups of land cells in a grid."
source: leetcode
source_id: "200"
url: https://leetcode.com/problems/number-of-islands/
difficulty: Medium
uses: [depth-first-search, breadth-first-search, union-find]
languages: [python]
tags: [graphs, matrices]
status: unsolved
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Problem in my own words

A grid contains land (`1`) and water (`0`). Land cells that touch at a side form one island. Return how many islands there are.

## Constraints

A grid of up to about 300 by 300. Check the judge page for the exact limits.

## Key observation

The grid is a graph: cells are vertices and touching land cells are joined. Counting islands means counting connected components, so start a new search at every land cell that no earlier search reached.

## Approaches

### Brute force

For each land cell, search again whether it is connected to an earlier one. O(cells^2) time in the worst case.

### Optimal: flood fill

At each unvisited land cell, add one island and mark everything connected to it. O(rows * columns) time and space.

## Solution

```python
def count_islands(grid: list[list[str]]) -> int:
    """Return the number of connected land areas."""
    unvisited = {(row, column) for row, line in enumerate(grid) for column, cell in enumerate(line) if cell == "1"}
    islands = 0
    while unvisited:
        islands += 1
        waiting = [unvisited.pop()]
        while waiting:
            row, column = waiting.pop()
            for cell in ((row + 1, column), (row - 1, column), (row, column + 1), (row, column - 1)):
                if cell in unvisited:
                    unvisited.remove(cell)
                    waiting.append(cell)
    return islands


assert count_islands([list("11000"), list("11000"), list("00100"), list("00011")]) == 3
assert count_islands([list("000")]) == 0
assert count_islands([list("1" * 300) for _ in range(300)]) == 1
```

## Edge cases and pitfalls

- The cells contain the characters `"1"` and `"0"`, not numbers.
- Cells that touch only at a corner are not connected.
- Mark a cell when it is added to the stack, not when it is taken out, or it is added several times.
- Recursion can be 90000 levels deep, so use your own stack.

## What this problem teaches

Many grid problems are graph problems. Counting components takes one search per component, with `depth-first-search`, `breadth-first-search` or `union-find`.
