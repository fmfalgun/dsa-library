---
slug: complexity-analysis
kind: concept
title: Complexity analysis
summary: Describes how the time and memory of an algorithm grow with input size, using O, Omega and Theta notation.
type: math
aliases: [big-o notation, asymptotic analysis, time complexity]
related: [amortized-analysis]
tags: [complexity, math, recursion]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

Seconds depend on the machine, the language and the input. Growth does not. If the input doubles, a linear algorithm does twice the work, a quadratic one four times, and a logarithmic one only a single extra step. Complexity analysis keeps the growth and drops the constants.

## How it works

Let `n` be the input size, and let `f` and `g` be cost functions.

| Notation | Meaning | Definition |
| --- | --- | --- |
| f = O(g) | grows no faster than g (upper bound) | there are c > 0 and n0 with f(n) <= c * g(n) for all n >= n0 |
| f = Omega(g) | grows at least as fast as g (lower bound) | there are c > 0 and n0 with f(n) >= c * g(n) for all n >= n0 |
| f = Theta(g) | same growth (tight bound) | f = O(g) and f = Omega(g) |
| f = o(g) | strictly slower growth | f(n) / g(n) tends to 0 |
| f = omega(g) | strictly faster growth | f(n) / g(n) tends to infinity |

**Bounds and cases are different things.** Best, average and worst case choose which input of size n we look at. O, Omega and Theta then bound the cost function of that case. Insertion sort is Theta(n) in its best case and Theta(n^2) in its worst case.

**Rules for reading code**

1. Steps in sequence add up, and the largest term wins: O(n) + O(n^2) = O(n^2).
2. Nested independent loops multiply: n times m iterations is O(n * m).
3. A loop that multiplies or divides its counter by a constant runs O(log n) times.
4. Dependent loops need a sum: `for i in range(n): for j in range(i)` runs 0 + 1 + ... + (n - 1) = n(n - 1)/2 times, so Theta(n^2).
5. Recursion gives a recurrence, solved below.

**Sums worth remembering**

| Sum | Value | Growth |
| --- | --- | --- |
| 1 + 2 + ... + n | n(n + 1)/2 | Theta(n^2) |
| 1 + 2 + 4 + ... + 2^k | 2^(k+1) - 1 | Theta(2^k), the last term dominates |
| n + n/2 + n/4 + ... | less than 2n | Theta(n) |
| 1 + 1/2 + 1/3 + ... + 1/n | about ln n | Theta(log n) |
| log 1 + log 2 + ... + log n | log(n!) | Theta(n log n) |

**Recurrences: the master theorem.** For T(n) = a T(n/b) + f(n) with a >= 1 and b > 1, compare f(n) with n^e, where e = log base b of a:

| Case | Condition | Result |
| --- | --- | --- |
| 1 | f(n) = O(n^(e - eps)) for some eps > 0 | T(n) = Theta(n^e) |
| 2 | f(n) = Theta(n^e) | T(n) = Theta(n^e log n) |
| 3 | f(n) = Omega(n^(e + eps)), and a f(n/b) <= c f(n) for some c < 1 | T(n) = Theta(f(n)) |

| Recurrence | Example | Result |
| --- | --- | --- |
| T(n) = T(n/2) + 1 | binary search | Theta(log n) |
| T(n) = 2T(n/2) + 1 | visiting a balanced tree | Theta(n) |
| T(n) = 2T(n/2) + n | merge sort | Theta(n log n) |
| T(n) = 3T(n/2) + n | Karatsuba multiplication | Theta(n^1.585) |
| T(n) = T(n - 1) + 1 | linear recursion | Theta(n) |
| T(n) = T(n - 1) + n | quicksort, worst case | Theta(n^2) |
| T(n) = 2T(n - 1) + 1 | Towers of Hanoi | Theta(2^n) |

The last three shrink by subtraction, not division, so the master theorem does not apply. Expand them by hand.

## Operations and complexity

Common growth rates, slowest first, with the value at n = 1,000,000:

| Growth | Value | Typical source |
| --- | --- | --- |
| O(1) | 1 | array indexing |
| O(log n) | about 20 | binary search |
| O(sqrt n) | 1,000 | trial division |
| O(n) | 10^6 | one pass |
| O(n log n) | about 2 * 10^7 | comparison sorting |
| O(n^2) | 10^12 | all pairs |
| O(2^n), O(n!) | not usable | subsets, permutations |

As a rough guide, a judge allows about 10^8 simple operations per second in C++ and about 10^7 in plain Python:

| Largest n | Usually fast enough |
| --- | --- |
| 10 | O(n!) |
| 20 | O(2^n) |
| 500 | O(n^3) |
| 5,000 | O(n^2) |
| 10^6 | O(n log n) |
| 10^8 | O(n) in a compiled language, or O(log n) |

## Implementation

Counting steps is a good way to check an analysis:

```python
"""Counts loop iterations to confirm the growth rates predicted by analysis."""


def count_halvings(size):
    """Return how many times size can be halved before reaching 1: floor(log2 n)."""
    steps = 0
    while size > 1:
        size //= 2
        steps += 1
    return steps


def count_dependent_pairs(size):
    """Return the iterations of a triangular double loop: n(n - 1) / 2."""
    steps = 0
    for outer in range(size):
        for _ in range(outer):
            steps += 1
    return steps


assert count_halvings(1_000_000) == 19
assert count_halvings(2_000_000) == 20  # doubling n adds one step
assert count_dependent_pairs(100) == 100 * 99 // 2
assert count_dependent_pairs(200) == 200 * 199 // 2  # doubling n: about 4 times
```

## Variants

- **Space complexity**: memory as a function of n. Auxiliary space leaves out the input itself. Recursion depth counts, because each active call holds a stack frame.
- **Amortized cost**: average per operation over a worst-case sequence. See amortized-analysis.
- **Expected cost**: average over random choices, such as a random pivot.
- **Several parameters**: graph algorithms use V and E, and string matching uses n and m. Do not merge them into one n.
- **Output-sensitive**: the cost also depends on the answer size k, as in O(n + k).

## When to use / signals in a problem

- Read the constraints first. They tell you which complexity the author expects.
- Compare two approaches before coding either one.
- Explain why a solution is slow, then attack the dominant term.

## Pitfalls

- Using O when you mean Theta. "Merge sort is O(n^2)" is true but useless.
- Thinking O means worst case and Omega means best case. They are bounds, not cases.
- Hidden costs in Python: `x in some_list`, `list.pop(0)` and slicing are all O(n).
- Building a string with `+=` in a loop can copy it every time, giving O(n^2). Use `"".join(parts)`.
- Ignoring constants for small n. Insertion sort beats merge sort on tiny arrays.
- Pseudo-polynomial costs: O(n * W) for knapsack depends on the value W, which is exponential in the number of bits of W.

## Notes

For exams: to order functions by growth, take logarithms. For example, n^(log n) has logarithm (log n)^2, and 2^n has logarithm n, so 2^n grows faster. Also log(n!) = Theta(n log n), which is where the lower bound for comparison sorting comes from.
