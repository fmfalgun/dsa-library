---
slug: euclidean-gcd
kind: concept
title: Euclidean algorithm for GCD
summary: Finds the greatest common divisor by repeatedly replacing a pair with (b, a mod b), in O(log min(a, b)).
type: algorithm
aliases: [gcd, greatest common divisor, extended euclidean algorithm, lcm]
complexity:
  gcd: {time: "O(log min(a, b))", space: "O(1)"}
  extended: {time: "O(log min(a, b))", space: "O(1)"}
prerequisites: [recursion, complexity-analysis]
tags: [math, number-theory]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

You want to cover a 48 by 18 floor with the largest possible equal square tiles. Two 18 by 18 squares fit, leaving a strip of 12 by 18. A tile that fits the whole floor must also fit this strip. So solve the smaller strip instead.

## How it works

The **greatest common divisor** gcd(a, b) is the largest number that divides both.

```text
gcd(a, 0) = a
gcd(a, b) = gcd(b, a mod b)
```

gcd(48, 18):

| a | b | a mod b |
| --- | --- | --- |
| 48 | 18 | 12 |
| 18 | 12 | 6 |
| 12 | 6 | 0 |
| 6 | 0 | the answer is 6 |

**Why it is correct.** Write a = q * b + r. Any number that divides a and b also divides r = a - q * b. Any number that divides b and r also divides a. So the pairs (a, b) and (b, r) have the same common divisors.

**Why it is fast.** After two steps, the larger number is less than half of what it was, because a mod b < a/2 whenever b <= a. The slowest inputs are neighbouring Fibonacci numbers.

**Least common multiple**: `lcm(a, b) = a / gcd(a, b) * b`.

**Extended version.** It also finds whole numbers x and y with `a * x + b * y = gcd(a, b)` (Bezout's identity). For 48 and 18: 48 * (-1) + 18 * 3 = 6.

**Modular inverse.** If gcd(a, m) = 1, then a * x + m * y = 1, so x is the inverse of a modulo m. This is how RSA computes its private key.

## Operations and complexity

| Task | Time |
| --- | --- |
| gcd | O(log min(a, b)) divisions |
| extended gcd, modular inverse | O(log min(a, b)) divisions |
| gcd of n numbers up to M | O(n + log M) divisions |

For very large numbers, each division also takes time that depends on the number of digits.

## Implementation

```python
"""Euclidean algorithm, its extended form, and the modular inverse."""


def greatest_common_divisor(first, second):
    """Return the largest number dividing both; the gcd of 0 and 0 is 0."""
    first, second = abs(first), abs(second)
    while second:
        first, second = second, first % second
    return first


def least_common_multiple(first, second):
    """Return the smallest non-negative common multiple; 0 if either number is 0."""
    if first == 0 or second == 0:
        return 0
    return abs(first // greatest_common_divisor(first, second) * second)


def extended_gcd(first, second):
    """Return (divisor, x, y) with first * x + second * y == divisor, for non-negative input."""
    x, next_x = 1, 0
    y, next_y = 0, 1
    while second:
        quotient, remainder = divmod(first, second)
        first, second = second, remainder
        x, next_x = next_x, x - quotient * next_x
        y, next_y = next_y, y - quotient * next_y
    return first, x, y


def modular_inverse(number, modulus):
    """Return the inverse of number modulo modulus; raise ValueError if there is none."""
    divisor, x, _ = extended_gcd(number % modulus, modulus)
    if divisor != 1:
        raise ValueError("number and modulus have a common divisor")
    return x % modulus


assert greatest_common_divisor(48, 18) == 6 and greatest_common_divisor(0, 5) == 5
assert least_common_multiple(4, 6) == 12
assert extended_gcd(48, 18) == (6, -1, 3)
assert modular_inverse(3, 11) == 4 == pow(3, -1, 11)
```

In real Python code, use `math.gcd`, `math.lcm` and `pow(a, -1, m)`.

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>

/* Returns the greatest common divisor of two non-negative numbers. */
long long greatest_common_divisor(long long first, long long second) {
    while (second != 0) {
        long long rest = first % second;
        first = second;
        second = rest;
    }
    return first;
}

/* Returns the gcd and sets x and y so that first * x + second * y equals it. */
long long extended_gcd(long long first, long long second, long long *x, long long *y) {
    if (second == 0) {
        *x = 1;
        *y = 0;
        return first;
    }
    long long inner_x, inner_y;
    long long divisor = extended_gcd(second, first % second, &inner_x, &inner_y);
    *x = inner_y;
    *y = inner_x - first / second * inner_y;
    return divisor;
}

int main(void) {
    long long x, y;
    assert(greatest_common_divisor(48, 18) == 6 && greatest_common_divisor(0, 5) == 5);
    assert(extended_gcd(240, 46, &x, &y) == 2 && 240 * x + 46 * y == 2);
    return 0;
}
```

### C++

```cpp
#include <cassert>
#include <numeric>
#include <optional>
#include <utility>

/// Returns the inverse of number modulo modulus, or nothing if they share a divisor.
std::optional<long long> modular_inverse(long long number, long long modulus) {
    long long previous = modulus, current = number % modulus;
    long long previous_factor = 0, factor = 1;  // factor * number = current (mod modulus)
    while (current != 0) {
        const long long quotient = previous / current;
        previous = std::exchange(current, previous - quotient * current);
        previous_factor = std::exchange(factor, previous_factor - quotient * factor);
    }
    if (previous != 1) return std::nullopt;
    return (previous_factor % modulus + modulus) % modulus;
}

int main() {
    assert(std::gcd(48, 18) == 6);  // std::gcd and std::lcm come with <numeric>
    assert(modular_inverse(3, 11) == 4 && !modular_inverse(6, 9));
}
```

### C# (.NET)

```csharp
using static Algorithms;

Check(GreatestCommonDivisor(48, 18) == 6 && LeastCommonMultiple(4, 6) == 12);
var (divisor, x, y) = ExtendedGcd(240, 46);
Check(divisor == 2 && 240 * x + 46 * y == 2);

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}

static class Algorithms
{
    // Returns the greatest common divisor of two non-negative numbers.
    public static long GreatestCommonDivisor(long first, long second)
    {
        while (second != 0) (first, second) = (second, first % second);
        return first;
    }

    // Returns the least common multiple; dividing first avoids an overflow.
    public static long LeastCommonMultiple(long first, long second) =>
        first == 0 || second == 0 ? 0 : first / GreatestCommonDivisor(first, second) * second;

    // Returns (gcd, x, y) with first * x + second * y == gcd.
    public static (long Divisor, long X, long Y) ExtendedGcd(long first, long second)
    {
        if (second == 0) return (first, 1, 0);
        var (divisor, x, y) = ExtendedGcd(second, first % second);
        return (divisor, y, x - first / second * y);
    }
}
```

### Go

```go
package main

// greatestCommonDivisor works for two non-negative numbers.
func greatestCommonDivisor(first, second int) int {
	for second != 0 {
		first, second = second, first%second
	}
	return first
}

// extendedGcd returns the gcd and x, y with first*x + second*y == gcd.
func extendedGcd(first, second int) (divisor, x, y int) {
	if second == 0 {
		return first, 1, 0
	}
	divisor, x, y = extendedGcd(second, first%second)
	return divisor, y, x - first/second*y
}

// check panics when a condition does not hold.
func check(condition bool) {
	if !condition {
		panic("check failed")
	}
}

func main() {
	check(greatestCommonDivisor(48, 18) == 6 && greatestCommonDivisor(0, 5) == 5)
	divisor, x, y := extendedGcd(240, 46)
	check(divisor == 2 && 240*x+46*y == 2)
}
```

### Java

```java
public class Main {
    /** Returns the greatest common divisor of two non-negative numbers. */
    static long greatestCommonDivisor(long first, long second) {
        return second == 0 ? first : greatestCommonDivisor(second, first % second);
    }

    /** Returns the least common multiple; dividing first avoids an overflow. */
    static long leastCommonMultiple(long first, long second) {
        return first == 0 || second == 0 ? 0 : first / greatestCommonDivisor(first, second) * second;
    }

    /** Throws when a condition does not hold. */
    static void check(boolean condition) {
        if (!condition) throw new AssertionError("check failed");
    }

    public static void main(String[] args) {
        check(greatestCommonDivisor(48, 18) == 6 && greatestCommonDivisor(0, 5) == 5);
        check(leastCommonMultiple(4, 6) == 12);
        check(java.math.BigInteger.valueOf(3).modInverse(java.math.BigInteger.valueOf(11)).intValue() == 4);
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';

/** Returns the greatest common divisor of two non-negative integers. */
function greatestCommonDivisor(first, second) {
  while (second !== 0) [first, second] = [second, first % second];
  return first;
}

/** Returns [gcd, x, y] with first * x + second * y === gcd. */
function extendedGcd(first, second) {
  if (second === 0) return [first, 1, 0];
  const [divisor, x, y] = extendedGcd(second, first % second);
  return [divisor, y, x - Math.floor(first / second) * y];
}

assert.equal(greatestCommonDivisor(48, 18), 6);
const [divisor, x, y] = extendedGcd(240, 46);
assert.equal(divisor, 2);
assert.equal(240 * x + 46 * y, 2);
```

### Rust

```rust
/// Returns the greatest common divisor.
fn greatest_common_divisor(first: u64, second: u64) -> u64 {
    if second == 0 { first } else { greatest_common_divisor(second, first % second) }
}

/// Returns (gcd, x, y) with first * x + second * y == gcd.
fn extended_gcd(first: i64, second: i64) -> (i64, i64, i64) {
    if second == 0 {
        return (first, 1, 0);
    }
    let (divisor, x, y) = extended_gcd(second, first % second);
    (divisor, y, x - first / second * y)
}

/// Returns the inverse of number modulo modulus, or None if they share a divisor.
fn modular_inverse(number: i64, modulus: i64) -> Option<i64> {
    let (divisor, x, _) = extended_gcd(number, modulus);
    (divisor == 1).then(|| x.rem_euclid(modulus))
}

fn main() {
    assert_eq!(greatest_common_divisor(48, 18), 6);
    assert_eq!((modular_inverse(3, 11), modular_inverse(6, 9)), (Some(4), None));
}
```

## Variants

- **Binary GCD (Stein)**: uses only subtraction and shifts. Useful where division is slow.
- **Subtraction version**: replaces the larger number by the difference. Can take very long, as for gcd(10^9, 1).
- **Linear equations**: a * x + b * y = c has whole-number solutions exactly when gcd(a, b) divides c.
- **Chinese remainder theorem**: joins several remainder conditions into one, using inverses.

## When to use / signals in a problem

- Reducing fractions, common cycle lengths, equal groups.
- "When do two repeating events meet again?" uses the lcm.
- Division under a modulus.
- Measuring an amount with two jugs: possible when the gcd divides it.

## Pitfalls

- Overflow in `a * b / gcd`. Divide first: `a / gcd * b`.
- Forgetting that gcd(a, 0) = a.
- Negative numbers: `%` can be negative in C and Java, so take absolute values first.
- Asking for an inverse that does not exist, when the numbers share a divisor.
- Extending the lcm to many numbers: it grows very fast.

## Notes

For positive a and b, gcd(a, b) * lcm(a, b) = a * b. This does not hold in the same form for three numbers. Lame's theorem: the number of divisions is at most five times the number of decimal digits of the smaller number.
