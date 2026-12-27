---
slug: python-basics
kind: concept
title: "Python basics"
summary: "Values, conditions, loops, functions, collections, files and errors in Python, with the differences from C."
type: language
aliases: []
prerequisites: []
related: []
tags: [python, language-basics]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Overview

Python runs a file from top to bottom, without a separate compile step: `python3 file.py`. Three ideas explain most of the syntax:

- **Indentation is the block.** There are no braces. A line ending in `:` opens a block, and the lines indented below it belong to it.
- **A variable is a name for an object.** It has no declared type, and it can name a different object later. Assignment never copies the object.
- **Everything is an object**, including numbers, functions and classes.

Compared with C: no `main` is needed, no semicolons, no manual memory management, and integers never overflow.

## Syntax at a glance

| Task | Python |
| --- | --- |
| Assign | `count = 5` |
| Swap | `a, b = b, a` |
| Condition | `if x > 0:` then `elif x == 0:` then `else:` |
| Logic | `and`, `or`, `not` |
| Count from 0 to 4 | `for i in range(5):` |
| Loop over items | `for item in items:` |
| Loop with positions | `for i, item in enumerate(items):` |
| Whole-number division | `7 // 2` gives 3; `7 / 2` gives 3.5 |
| Power | `2 ** 10` |
| Text with values | `f"{name} is {age}"` |
| Length | `len(items)` |
| Last item | `items[-1]` |
| Part of a list | `items[1:3]` (position 3 is not included) |
| Read a line | `input()` returns text; use `int(input())` for a number |
| Nothing | `None`, tested with `is None` |

| Collection | Literal | Use it for |
| --- | --- | --- |
| list | `[1, 2, 3]` | ordered items that change |
| tuple | `(1, 2)` | a fixed group of values |
| dict | `{"a": 1}` | finding a value by key |
| set | `{1, 2}` | membership and removing repeats |

## Examples

### Values, conditions and loops

```python
def describe(number: int) -> str:
    """Return a word for the sign of number."""
    if number > 0:
        return "positive"
    if number == 0:
        return "zero"
    return "negative"


def first_square_above(limit: int) -> int:
    """Return the first square number above limit."""
    root = 0
    while root * root <= limit:
        root += 1
    return root * root


assert [describe(number) for number in (5, 0, -5)] == ["positive", "zero", "negative"]
assert first_square_above(50) == 64
assert 2 ** 100 == 1267650600228229401496703205376  # integers have no size limit
assert (7 // 2, -7 // 2, -7 % 3) == (3, -4, 2)  # rounds down, unlike C
```

The parts `: int` and `-> str` are **type hints**. The arrow says what the function returns. Python itself does not check them; they help readers, editors and tools such as mypy.

### Collections and text

```python
marks = {"Asha": 81, "Ravi": 67}
marks["Meena"] = 92  # add or replace
assert marks.get("Kiran", 0) == 0  # a default instead of an error
assert sorted(marks) == ["Asha", "Meena", "Ravi"]

names = ["b", "a"]
names.append("c")
names.sort()
assert names == ["a", "b", "c"] and names[::-1] == ["c", "b", "a"]

point = (3, 4)
x, y = point  # unpacking
assert x + y == 7

text = "red,green,blue"
colours = text.split(",")
assert "-".join(colours) == "red-green-blue"
assert f"{len(colours)} colours, {2 / 3:.2f}" == "3 colours, 0.67"
```

### Functions: default, named and many arguments

```python
def join_words(*words: str, separator: str = " ") -> str:
    """Join any number of words; separator must be given by name."""
    return separator.join(words)


def smallest_and_largest(numbers: list[int]) -> tuple[int, int]:
    """Return two results as a tuple."""
    return min(numbers), max(numbers)


assert join_words("a", "b") == "a b"
assert join_words("a", "b", separator="-") == "a-b"
low, high = smallest_and_largest([4, 1, 9])
assert (low, high) == (1, 9)
```

### Errors and files

```python
import pathlib
import tempfile


def parse_age(text: str) -> int:
    """Return the age in text; raise ValueError if it is not a sensible number."""
    age = int(text)  # raises ValueError by itself for "abc"
    if not 0 <= age <= 150:
        raise ValueError(f"unlikely age: {age}")
    return age


def is_valid_age(text: str) -> bool:
    """Return whether text is a sensible age."""
    try:
        parse_age(text)
    except ValueError:
        return False
    return True


assert is_valid_age("42") and not is_valid_age("abc") and not is_valid_age("900")

with tempfile.TemporaryDirectory() as folder:
    path = pathlib.Path(folder, "notes.txt")
    path.write_text("one\ntwo\n", encoding="utf-8")
    with open(path, encoding="utf-8") as file:  # closed automatically, even after an error
        lines = [line.rstrip("\n") for line in file]
assert lines == ["one", "two"]
```

## Pitfalls

- `b = a` does not copy a list; both names show the same one. Use `a.copy()`.
- A default value such as `items=[]` is created once and shared by all calls. Use `None` and create the list inside.
- `==` compares values and `is` compares identity. Use `is` only for `None`, `True` and `False`.
- `{}` is an empty dict. An empty set is `set()`.
- Changing a list while looping over it skips items. Loop over a copy.
- `0`, `""`, `[]` and `None` all count as false, so `if not value` cannot tell them apart.

## Notes

- Names: `lower_case` for variables and functions, `CapWords` for classes, `UPPER_CASE` for constants.
- `if __name__ == "__main__":` guards code that should run only when the file is started directly, not when it is imported.
- `python3 -i file.py` runs a file and leaves you at a prompt to try things out.
