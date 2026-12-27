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
