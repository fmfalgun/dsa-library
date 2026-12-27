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

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>
#include <stdbool.h>
#include <stdlib.h>
#include <string.h>

typedef struct {
    char *items;
    size_t size, capacity;
} Stack;

/* Puts value on top, doubling the block when it is full. Aborts when out of memory. */
void push(Stack *stack, char value) {
    if (stack->size == stack->capacity) {
        stack->capacity = stack->capacity ? 2 * stack->capacity : 4;
        char *grown = realloc(stack->items, stack->capacity);
        if (grown == NULL) abort();
        stack->items = grown;
    }
    stack->items[stack->size++] = value;
}

/* Removes the top into *value; returns false when the stack is empty. */
bool pop(Stack *stack, char *value) {
    if (stack->size == 0) return false;
    *value = stack->items[--stack->size];
    return true;
}

/* Returns whether every bracket in text is closed in the right order. */
bool is_balanced(const char *text) {
    const char *opening = "([{", *closing = ")]}";
    Stack opened = {0};
    bool valid = true;
    for (; *text != '\0' && valid; text++) {
        const char *found = strchr(closing, *text);
        char top;
        if (strchr(opening, *text)) push(&opened, *text);
        else if (found) valid = pop(&opened, &top) && top == opening[found - closing];
    }
    valid = valid && opened.size == 0;
    free(opened.items);
    return valid;
}

int main(void) {
    assert(is_balanced("{[()]}") && is_balanced(""));
    assert(!is_balanced("(]") && !is_balanced("((") && !is_balanced(")"));
    return 0;
}
```

### C++

```cpp
#include <cassert>
#include <stdexcept>
#include <string>
#include <utility>
#include <vector>

/// Last-in, first-out collection on top of a vector.
template <typename T>
class Stack {
public:
    bool empty() const { return items_.empty(); }

    /// Puts value on top.
    void push(T value) { items_.push_back(std::move(value)); }

    /// Removes and returns the top; throws std::out_of_range when empty.
    T pop() {
        if (items_.empty()) throw std::out_of_range("pop from an empty stack");
        T top = std::move(items_.back());
        items_.pop_back();
        return top;
    }

private:
    std::vector<T> items_;
};

/// Returns whether every bracket in text is closed in the right order.
bool is_balanced(const std::string& text) {
    const std::string opening = "([{", closing = ")]}";
    Stack<char> opened;
    for (char character : text) {
        if (opening.find(character) != std::string::npos) opened.push(character);
        auto kind = closing.find(character);
        if (kind == std::string::npos) continue;
        if (opened.empty() || opened.pop() != opening[kind]) return false;
    }
    return opened.empty();
}

int main() {
    assert(is_balanced("{[()]}") && is_balanced(""));
    assert(!is_balanced("(]") && !is_balanced("((") && !is_balanced(")"));
    // In real code, use std::stack.
}
```

### C# (.NET)

```csharp
Check(Brackets.IsBalanced("{[()]}") && Brackets.IsBalanced(""));
Check(!Brackets.IsBalanced("(]") && !Brackets.IsBalanced("((") && !Brackets.IsBalanced(")"));

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}

// Last-in, first-out collection on a growing array. In real code, use Stack<T>.
class ArrayStack<T>
{
    private T[] items = new T[4];

    public int Count { get; private set; }

    // Puts value on top, doubling the array when it is full.
    public void Push(T value)
    {
        if (Count == items.Length) Array.Resize(ref items, 2 * items.Length);
        items[Count++] = value;
    }

    // Removes and returns the top; throws when empty.
    public T Pop() =>
        Count > 0 ? items[--Count] : throw new InvalidOperationException("pop from an empty stack");
}

static class Brackets
{
    // Returns whether every bracket in text is closed in the right order.
    public static bool IsBalanced(string text)
    {
        const string opening = "([{", closing = ")]}";
        var opened = new ArrayStack<char>();
        foreach (var character in text)
        {
            if (opening.Contains(character)) opened.Push(character);
            var kind = closing.IndexOf(character);
            if (kind >= 0 && (opened.Count == 0 || opened.Pop() != opening[kind])) return false;
        }
        return opened.Count == 0;
    }
}
```

### Go

```go
package main

import "strings"

// stack is a last-in, first-out collection on top of a slice.
type stack[T any] struct{ items []T }

// push puts value on top.
func (s *stack[T]) push(value T) { s.items = append(s.items, value) }

// pop removes and returns the top; ok is false when the stack is empty.
func (s *stack[T]) pop() (top T, ok bool) {
	if len(s.items) == 0 {
		return top, false
	}
	last := len(s.items) - 1
	top = s.items[last]
	s.items = s.items[:last]
	return top, true
}

// isBalanced reports whether every bracket in text is closed in the right order.
func isBalanced(text string) bool {
	const opening, closing = "([{", ")]}"
	var opened stack[rune]
	for _, character := range text {
		if strings.ContainsRune(opening, character) {
			opened.push(character)
		}
		kind := strings.IndexRune(closing, character)
		if kind < 0 {
			continue
		}
		if top, ok := opened.pop(); !ok || top != rune(opening[kind]) {
			return false
		}
	}
	return len(opened.items) == 0
}

func main() {
	if !isBalanced("{[()]}") || !isBalanced("") {
		panic("should be balanced")
	}
	if isBalanced("(]") || isBalanced("((") || isBalanced(")") {
		panic("should not be balanced")
	}
}
```

### Java

```java
import java.util.Arrays;
import java.util.NoSuchElementException;

public class Main {
    /** Last-in, first-out collection of characters on a growing array. */
    static class CharStack {
        private char[] items = new char[4];
        private int size;

        boolean isEmpty() {
            return size == 0;
        }

        /** Puts value on top, doubling the array when it is full. */
        void push(char value) {
            if (size == items.length) items = Arrays.copyOf(items, 2 * size);
            items[size++] = value;
        }

        /** Removes and returns the top; throws when empty. */
        char pop() {
            if (size == 0) throw new NoSuchElementException("pop from an empty stack");
            return items[--size];
        }
    }

    /** Returns whether every bracket in text is closed in the right order. */
    static boolean isBalanced(String text) {
        String opening = "([{";
        String closing = ")]}";
        CharStack opened = new CharStack();
        for (char character : text.toCharArray()) {
            if (opening.indexOf(character) >= 0) opened.push(character);
            int kind = closing.indexOf(character);
            if (kind >= 0 && (opened.isEmpty() || opened.pop() != opening.charAt(kind))) return false;
        }
        return opened.isEmpty();
    }

    /** Throws when a condition does not hold. */
    static void check(boolean condition) {
        if (!condition) throw new AssertionError("check failed");
    }

    public static void main(String[] args) {
        check(isBalanced("{[()]}") && isBalanced(""));
        check(!isBalanced("(]") && !isBalanced("((") && !isBalanced(")"));
        // In real code, use ArrayDeque; java.util.Stack is outdated.
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';

/** Last-in, first-out collection. A plain array with push and pop is also a stack. */
class Stack {
  #items = [];

  get size() {
    return this.#items.length;
  }

  /** Puts value on top. */
  push(value) {
    this.#items.push(value);
  }

  /** Removes and returns the top; throws when empty (a plain array returns undefined). */
  pop() {
    if (this.size === 0) throw new RangeError('pop from an empty stack');
    return this.#items.pop();
  }
}

/** Returns whether every bracket in text is closed in the right order. */
function isBalanced(text) {
  const partner = { ')': '(', ']': '[', '}': '{' };
  const opened = new Stack();
  for (const character of text) {
    if ('([{'.includes(character)) opened.push(character);
    else if (character in partner && (opened.size === 0 || opened.pop() !== partner[character])) return false;
  }
  return opened.size === 0;
}

assert.ok(isBalanced('{[()]}') && isBalanced(''));
assert.ok(!isBalanced('(]') && !isBalanced('((') && !isBalanced(')'));
```

### Rust

```rust
/// Last-in, first-out collection on top of a vector. A plain `Vec` works the same way.
struct Stack<T> {
    items: Vec<T>,
}

impl<T> Stack<T> {
    /// Creates an empty stack.
    fn new() -> Self {
        Stack { items: Vec::new() }
    }

    /// Puts value on top.
    fn push(&mut self, value: T) {
        self.items.push(value);
    }

    /// Removes and returns the top, or None when empty.
    fn pop(&mut self) -> Option<T> {
        self.items.pop()
    }

    /// Returns whether nothing is stored.
    fn is_empty(&self) -> bool {
        self.items.is_empty()
    }
}

/// Returns whether every bracket in text is closed in the right order.
fn is_balanced(text: &str) -> bool {
    let mut opened = Stack::new();
    for character in text.chars() {
        let partner = match character {
            '(' | '[' | '{' => {
                opened.push(character);
                continue;
            }
            ')' => '(',
            ']' => '[',
            '}' => '{',
            _ => continue,
        };
        if opened.pop() != Some(partner) {
            return false;
        }
    }
    opened.is_empty()
}

fn main() {
    assert!(is_balanced("{[()]}") && is_balanced(""));
    assert!(!is_balanced("(]") && !is_balanced("((") && !is_balanced(")"));
}
```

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
