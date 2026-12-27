---
slug: python-features
kind: concept
title: "Python language features"
summary: "Comprehensions, generators, first-class functions, closures, decorators, context managers, unpacking and pattern matching."
type: language
aliases: []
prerequisites: [python-basics]
related: []
tags: [python]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Overview

These features make Python code short. All of them build on two facts: functions are ordinary objects, and `for` works with anything that can hand out items one by one.

## Syntax at a glance

| Feature | Example |
| --- | --- |
| List comprehension | `[x * x for x in numbers if x > 0]` |
| Dict comprehension | `{word: len(word) for word in words}` |
| Generator expression | `sum(x * x for x in numbers)` |
| Generator function | a function with `yield` |
| Small function | `lambda x: x + 1` |
| Unpacking | `first, *rest = items` |
| Spread into a call | `f(*items, **options)` |
| Decorator | `@name` above a function |
| Context manager | `with open(path) as file:` |
| Assign inside a condition | `while (line := read()) != "":` |
| Choose a value | `"even" if n % 2 == 0 else "odd"` |
| Match a shape | `match value:` with `case` |

## Examples

### Comprehensions and generators

A list comprehension builds the whole list. A generator produces one item at a time, so it can even be endless.

```python
from collections.abc import Iterator
from itertools import islice


def fibonacci() -> Iterator[int]:
    """Yield the Fibonacci numbers without end."""
    current, following = 0, 1
    while True:
        yield current  # pauses here until the next item is wanted
        current, following = following, current + following


assert [n * n for n in range(6) if n % 2 == 0] == [0, 4, 16]
assert {word: len(word) for word in ("tree", "heap")} == {"tree": 4, "heap": 4}
assert list(islice(fibonacci(), 8)) == [0, 1, 1, 2, 3, 5, 8, 13]

squares = (n * n for n in range(3))
assert list(squares) == [0, 1, 4]
assert list(squares) == []  # a generator can be used only once
```

### Functions as values, closures and decorators

```python
from collections.abc import Callable
from functools import wraps


def make_counter() -> Callable[[], int]:
    """Return a function that remembers how often it was called."""
    count = 0

    def step() -> int:
        """Add one and return the count."""
        nonlocal count  # change the outer variable instead of creating a new one
        count += 1
        return count

    return step


def remember(function: Callable[[int], int]) -> Callable[[int], int]:
    """Decorator: store every result so that it is computed only once."""
    known: dict[int, int] = {}

    @wraps(function)
    def wrapper(argument: int) -> int:
        """Look up the result or compute it."""
        if argument not in known:
            known[argument] = function(argument)
        return known[argument]

    return wrapper


@remember
def ways(steps: int) -> int:
    """Return the ways to climb steps with moves of 1 or 2."""
    return 1 if steps < 2 else ways(steps - 1) + ways(steps - 2)


counter = make_counter()
assert (counter(), counter()) == (1, 2)
assert ways(80) == 37889062373143906  # hopeless without remembering
people = [("Ravi", 30), ("Asha", 25)]
assert min(people, key=lambda person: person[1]) == ("Asha", 25)
```

Writing `@remember` above `ways` means the same as `ways = remember(ways)`. In real code, use `functools.cache`.

### Unpacking, pattern matching and context managers

```python
from collections.abc import Iterator
from contextlib import contextmanager


def area(shape: tuple) -> float:
    """Return the area of a shape given as a tuple."""
    match shape:
        case ("square", side):
            return side * side
        case ("rectangle", width, height) if width > 0 and height > 0:
            return width * height
        case _:
            raise ValueError(f"unknown shape: {shape}")


@contextmanager
def section(log: list[str], name: str) -> Iterator[None]:
    """Write the start and the end of a section, even if an error happens inside."""
    log.append(f"start {name}")
    try:
        yield
    finally:
        log.append(f"end {name}")


first, *middle, last = [1, 2, 3, 4]
assert (first, middle, last) == (1, [2, 3], 4)
assert {**{"a": 1, "b": 2}, "b": 3} == {"a": 1, "b": 3}
assert area(("square", 3)) == 9 and area(("rectangle", 2, 5)) == 10

log: list[str] = []
with section(log, "work"):
    log.append("working")
assert log == ["start work", "working", "end work"]
```

## Pitfalls

- A generator is empty after one pass. Store `list(generator)` if you need the items twice.
- Functions created in a loop all see the last value of the loop variable. Bind it with a default: `lambda i=i: i`.
- Without `nonlocal`, an assignment inside a nested function creates a new local variable.
- A decorator without `wraps` hides the name and the docstring of the original function.
- A comprehension with two loops and a condition is hard to read. Write a normal loop instead.

## Notes

- The standard library covers much of this: `itertools`, `functools` and `collections` are worth knowing for coding rounds.
- `async def` and `await` handle many waiting tasks, such as network calls, in one thread. They do not make calculations faster.
- In the standard build of CPython, threads do not run Python code in parallel because of the global interpreter lock (GIL). For heavy calculations, use several processes.
