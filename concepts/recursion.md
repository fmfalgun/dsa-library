---
slug: recursion
kind: concept
title: Recursion
summary: Solves a problem by calling the same function on smaller inputs until a base case answers directly.
type: technique
aliases: [recursive function]
prerequisites: [complexity-analysis]
tags: [recursion]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

To count the people in a queue, ask the person behind you how many are behind them, then add one. Everyone does the same, and the last person answers "zero" without asking. That last answer is the base case, and the "add one" is the recursive step.

## How it works

Every correct recursive function has three parts:

1. **Base case**: an input small enough to answer directly.
2. **Recursive case**: calls itself on a strictly smaller input.
3. **Combine**: builds the answer from the smaller answers.

Correctness follows from induction. If the base case is right, and the step is right whenever the smaller calls are right, then every call is right. So when you write recursion, trust the smaller call instead of tracing it.

**The call stack.** Each call gets a frame holding its parameters, local variables and return address. `factorial(3)` does this:

```text
factorial(3)            pushes a frame, waits
  factorial(2)          pushes a frame, waits
    factorial(1)        base case, returns 1
  returns 2 * 1 = 2
returns 3 * 2 = 6
```

The deepest point has 3 frames, so the space is O(n) even though no array is created.

**Order of work.** Code before the recursive call runs on the way down, and code after it runs on the way back up. Printing before the call counts down. Printing after the call counts up.

## Operations and complexity

Time is the number of calls times the work per call. Space is the greatest depth times the frame size.

| Shape | Example | Time | Depth |
| --- | --- | --- | --- |
| one call, n - 1 | factorial | O(n) | O(n) |
| one call, n / 2 | binary search, fast power | O(log n) | O(log n) |
| two calls, n / 2, linear combine | merge sort | O(n log n) | O(log n) |
| two calls, n - 1 | Towers of Hanoi | O(2^n) | O(n) |
| calls on n - 1 and n - 2 | naive Fibonacci | O(1.618^n) | O(n) |

## Implementation

```python
"""Classic recursive functions, from one call to two calls per level."""


def factorial(number):
    """Return number! for number >= 0; raise ValueError for negatives."""
    if number < 0:
        raise ValueError("factorial needs a non-negative number")
    if number <= 1:
        return 1
    return number * factorial(number - 1)


def fibonacci(position, memo=None):
    """Return the Fibonacci number at position, storing answers so each is computed once."""
    if memo is None:
        memo = {}
    if position < 2:
        return position
    if position not in memo:
        memo[position] = fibonacci(position - 1, memo) + fibonacci(position - 2, memo)
    return memo[position]


def hanoi(disks, source, target, spare):
    """Return the list of (from, to) moves that carry the disks from source to target."""
    if disks == 0:
        return []
    before = hanoi(disks - 1, source, spare, target)
    after = hanoi(disks - 1, spare, target, source)
    return before + [(source, target)] + after


assert factorial(5) == 120
assert fibonacci(50) == 12586269025
assert hanoi(2, "A", "C", "B") == [("A", "B"), ("A", "C"), ("B", "C")]
assert len(hanoi(10, "A", "C", "B")) == 2**10 - 1
```

## Variants

- **Tail recursion**: the recursive call is the last action, so a compiler can reuse the frame. C and C++ compilers often do this when optimising. CPython never does.
- **Mutual recursion**: A calls B and B calls A, as in recursive-descent parsers.
- **Memoised recursion**: stores answers to repeated calls. This is top-down dynamic-programming.
- **Backtracking**: makes a choice, recurses, then undoes the choice.
- **Explicit stack**: any recursion can be rewritten as a loop with your own stack.

## When to use / signals in a problem

- The data is recursive: trees, nested lists, expressions, folders.
- The answer for n is easy to state using the answer for a smaller n.
- You need every combination or arrangement.
- Prefer a loop when there is one simple recursive call and n can be large.

## Pitfalls

- Missing base case, or a step that skips it: `f(n - 2)` with the only base case at 0 never stops for odd n.
- Depth limits: CPython raises `RecursionError` near 1,000 frames by default. In C and C++ the program crashes with a stack overflow.
- Repeated work: naive Fibonacci recomputes the same values exponentially often.
- Copying on each call: slicing a list turns an O(n) recursion into O(n^2).
- Python default arguments are created once, so `memo={}` in the signature is shared between separate calls. Use `None`, as above.

## Notes

To convert recursion to a loop, push the starting input on a stack, then pop, process and push the smaller inputs until the stack is empty. For exams, practise tracing functions that print both before and after the recursive call.
