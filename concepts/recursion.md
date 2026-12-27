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

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>

/* Returns number! for 0 <= number <= 20. */
long long factorial(int number) {
    if (number <= 1) return 1; /* base case */
    return number * factorial(number - 1);
}

/* Moves disks from source to target and returns the number of moves. */
long hanoi(int disks, int *source, int *target, int *spare) {
    if (disks == 0) return 0;
    long moves = hanoi(disks - 1, source, spare, target);
    --*source;
    ++*target;
    return moves + 1 + hanoi(disks - 1, spare, target, source);
}

int main(void) {
    assert(factorial(5) == 120 && factorial(0) == 1);
    int left = 4, right = 0, middle = 0; /* the number of disks on each peg */
    assert(hanoi(4, &left, &right, &middle) == 15);
    assert(left == 0 && right == 4 && middle == 0);
    return 0;
}
```

### C++

```cpp
#include <cassert>
#include <string>
#include <unordered_map>
#include <vector>

/// Returns the Fibonacci number, remembering earlier answers.
long long fibonacci(int position, std::unordered_map<int, long long>& known) {
    if (position < 2) return position;
    if (auto found = known.find(position); found != known.end()) return found->second;
    long long answer = fibonacci(position - 1, known) + fibonacci(position - 2, known);
    return known[position] = answer;
}

/// Writes the moves "disk 1: A->C" that solve the towers of Hanoi.
void hanoi(int disks, char source, char target, char spare, std::vector<std::string>& moves) {
    if (disks == 0) return;
    hanoi(disks - 1, source, spare, target, moves);
    moves.push_back("disk " + std::to_string(disks) + ": " + source + "->" + target);
    hanoi(disks - 1, spare, target, source, moves);
}

int main() {
    std::unordered_map<int, long long> known;
    assert(fibonacci(50, known) == 12586269025);
    std::vector<std::string> moves;
    hanoi(2, 'A', 'C', 'B', moves);
    assert((moves == std::vector<std::string>{"disk 1: A->B", "disk 2: A->C", "disk 1: B->C"}));
}
```

### C# (.NET)

```csharp
using static Algorithms;

Check(Factorial(5) == 120 && Factorial(30).ToString() == "265252859812191058636308480000000");
Check(Hanoi(2, 'A', 'C', 'B').SequenceEqual([('A', 'B'), ('A', 'C'), ('B', 'C')]));
Check(Hanoi(10, 'A', 'C', 'B').Count() == 1023);

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}

static class Algorithms
{
    // Returns number!, as a number without a size limit.
    public static System.Numerics.BigInteger Factorial(int number) =>
        number <= 1 ? 1 : number * Factorial(number - 1);

    // Yields the moves that solve the towers of Hanoi.
    public static IEnumerable<(char From, char To)> Hanoi(int disks, char source, char target, char spare)
    {
        if (disks == 0) yield break;
        foreach (var move in Hanoi(disks - 1, source, spare, target)) yield return move;
        yield return (source, target);
        foreach (var move in Hanoi(disks - 1, spare, target, source)) yield return move;
    }
}
```

### Go

```go
package main

import "slices"

// factorial returns number! for 0 <= number <= 20.
func factorial(number int) int {
	if number <= 1 { // base case
		return 1
	}
	return number * factorial(number-1)
}

// hanoi returns the moves, such as "AC", that solve the towers of Hanoi.
func hanoi(disks int, source, target, spare string) []string {
	if disks == 0 {
		return nil
	}
	moves := append(hanoi(disks-1, source, spare, target), source+target)
	return append(moves, hanoi(disks-1, spare, target, source)...)
}

// check panics when a condition does not hold.
func check(condition bool) {
	if !condition {
		panic("check failed")
	}
}

func main() {
	check(factorial(5) == 120 && factorial(0) == 1)
	check(slices.Equal(hanoi(2, "A", "C", "B"), []string{"AB", "AC", "BC"}))
	check(len(hanoi(10, "A", "C", "B")) == 1023)
}
```

### Java

```java
import java.util.*;

public class Main {
    /** Returns number! for 0 <= number <= 20. */
    static long factorial(int number) {
        return number <= 1 ? 1 : number * factorial(number - 1);
    }

    /** Adds the moves, such as "AC", that solve the towers of Hanoi. */
    static void hanoi(int disks, String source, String target, String spare, List<String> moves) {
        if (disks == 0) return;
        hanoi(disks - 1, source, spare, target, moves);
        moves.add(source + target);
        hanoi(disks - 1, spare, target, source, moves);
    }

    /** Throws when a condition does not hold. */
    static void check(boolean condition) {
        if (!condition) throw new AssertionError("check failed");
    }

    public static void main(String[] args) {
        check(factorial(5) == 120 && factorial(0) == 1);
        List<String> moves = new ArrayList<>();
        hanoi(2, "A", "C", "B", moves);
        check(moves.equals(List.of("AB", "AC", "BC")));
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';

/** Returns number! as a BigInt. */
function factorial(number) {
  return number <= 1 ? 1n : BigInt(number) * factorial(number - 1);
}

/** Yields every value of a nested array, however deep: recursion fits nested data well. */
function* flatten(nested) {
  for (const item of nested) {
    if (Array.isArray(item)) yield* flatten(item);
    else yield item;
  }
}

/** Returns the moves, such as 'AC', that solve the towers of Hanoi. */
function hanoi(disks, source, target, spare) {
  if (disks === 0) return [];
  return [...hanoi(disks - 1, source, spare, target), source + target, ...hanoi(disks - 1, spare, target, source)];
}

assert.equal(factorial(25), 15511210043330985984000000n);
assert.deepEqual([...flatten([1, [2, [3, []], 4]])], [1, 2, 3, 4]);
assert.deepEqual(hanoi(2, 'A', 'C', 'B'), ['AB', 'AC', 'BC']);
```

### Rust

```rust
/// Returns number!, or None when it does not fit into 64 bits.
fn factorial(number: u64) -> Option<u64> {
    if number <= 1 {
        return Some(1); // base case
    }
    factorial(number - 1)?.checked_mul(number)
}

/// Adds the moves (from, to) that solve the towers of Hanoi.
fn hanoi(disks: u32, source: char, target: char, spare: char, moves: &mut Vec<(char, char)>) {
    if disks == 0 {
        return;
    }
    hanoi(disks - 1, source, spare, target, moves);
    moves.push((source, target));
    hanoi(disks - 1, spare, target, source, moves);
}

fn main() {
    assert_eq!(factorial(5), Some(120));
    assert_eq!(factorial(21), None);
    let mut moves = Vec::new();
    hanoi(2, 'A', 'C', 'B', &mut moves);
    assert_eq!(moves, [('A', 'B'), ('A', 'C'), ('B', 'C')]);
}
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
