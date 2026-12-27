---
slug: stack
kind: concept
title: Stack
summary: A collection where the last item added is the first removed, with O(1) push, pop and peek.
type: data-structure
aliases: [lifo]
complexity:
  push: {time: "O(1) amortized", space: "O(1)"}
  pop: {time: "O(1)", space: "O(1)"}
  peek: {time: "O(1)", space: "O(1)"}
  search: {time: "O(n)", space: "O(1)"}
prerequisites: [dynamic-array]
related: [linked-list, recursion]
tags: [stacks-queues]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

Think of a pile of plates. You add to the top and take from the top. The plate you put down last is the first one you pick up: last in, first out (LIFO).

## How it works

- `push(x)` puts x on top.
- `pop()` removes and returns the top. On an empty stack this is an error called underflow.
- `peek()` returns the top without removing it.

**On an array**, the top is the end of the array, so push is an append and pop removes the last item. Nothing shifts. **On a linked list**, the top is the head.

**Matching brackets.** Push each opening bracket. For each closing bracket, the top must be its partner. At the end the stack must be empty. For `{[()]}`:

| Read | Action | Stack (top at right) |
| --- | --- | --- |
| `{` | push | `{` |
| `[` | push | `{ [` |
| `(` | push | `{ [ (` |
| `)` | matches `(`, pop | `{ [` |
| `]` | matches `[`, pop | `{` |
| `}` | matches `{`, pop | empty, so valid |

**Evaluating postfix.** Push numbers. On an operator, pop the right operand, then the left, and push the result. `5 1 2 + 4 * + 3 -` gives 5 + (1 + 2) * 4 - 3 = 14.

**Infix to postfix (shunting-yard).** Send operands straight to the output. Before pushing an operator, pop operators of higher precedence, and those of equal precedence if the new operator is left-associative. Push `(`, and on `)` pop until `(`. So `a + b * c` becomes `a b c * +`.

## Operations and complexity

| Operation | Array | Linked list |
| --- | --- | --- |
| push | O(1) amortized, O(n) when it resizes | O(1) |
| pop | O(1) | O(1) |
| peek | O(1) | O(1) |
| search | O(n) | O(n) |
| memory | compact | one link per item |

## Implementation

```python
"""Array-based stack, plus two of its classic uses."""


class Stack:
    """Last-in, first-out collection stored in a Python list."""

    def __init__(self):
        """Start empty."""
        self._items = []

    def __len__(self):
        """Return the number of items."""
        return len(self._items)

    def push(self, value):
        """Put value on top."""
        self._items.append(value)

    def pop(self):
        """Remove and return the top; raise IndexError when empty."""
        if not self._items:
            raise IndexError("pop from an empty stack")
        return self._items.pop()

    def peek(self):
        """Return the top without removing it; raise IndexError when empty."""
        if not self._items:
            raise IndexError("peek at an empty stack")
        return self._items[-1]


def is_balanced(text):
    """Return whether every bracket in text is closed in the right order."""
    partner = {")": "(", "]": "[", "}": "{"}
    opened = Stack()
    for character in text:
        if character in partner.values():
            opened.push(character)
        elif character in partner:
            if len(opened) == 0 or opened.pop() != partner[character]:
                return False
    return len(opened) == 0


def evaluate_postfix(expression):
    """Return the value of a space-separated postfix expression using + - *."""
    operations = {
        "+": lambda left, right: left + right,
        "-": lambda left, right: left - right,
        "*": lambda left, right: left * right,
    }
    operands = Stack()
    for token in expression.split():
        if token in operations:
            right, left = operands.pop(), operands.pop()
            operands.push(operations[token](left, right))
        else:
            operands.push(int(token))
    return operands.pop()


assert is_balanced("{[()]}")
assert not is_balanced("(]") and not is_balanced("((")
assert evaluate_postfix("5 1 2 + 4 * + 3 -") == 14
```

In real Python code, use a plain `list` with `append` and `pop`.

## Variants

- **Min stack**: store the current minimum beside each item, so the minimum is O(1).
- **Monotonic stack**: kept in sorted order, to find the next greater or smaller element in O(n) total.
- **Two stacks in one array**: they grow from opposite ends and are full only when they meet.
- **Queue from two stacks**: push to one and pop from the other, refilling when it is empty. Amortized O(1).

## When to use / signals in a problem

- Nesting: brackets, tags, function calls.
- "Undo", "back", or "most recent".
- The nearest greater or smaller element.
- Depth-first search without recursion.
- Parsing and evaluating expressions.

## Pitfalls

- Popping an empty stack. Always check first.
- Swapping operands in postfix: the first pop is the right operand, which matters for `-` and `/`.
- Forgetting the final check that the stack is empty, which accepts `((`.
- Using `pop(0)` or `insert(0, x)` in Python. Both are O(n), and the front is the wrong end.

## Notes

If 1, 2, ..., n are pushed in that order, with pops allowed at any time, the number of possible pop orders is the Catalan number C(2n, n) / (n + 1): 5 for n = 3. The order 3, 1, 2 is impossible, because popping 3 first leaves 2 above 1. This is a common exam question.
