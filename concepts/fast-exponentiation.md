---
slug: fast-exponentiation
kind: concept
title: Fast exponentiation
summary: Computes a power with O(log n) multiplications by squaring; also works modulo a number and for matrices.
type: algorithm
aliases: [binary exponentiation, exponentiation by squaring, modular exponentiation]
complexity:
  power: {time: "O(log n)", space: "O(1)"}
  matrix-power: {time: "O(k^3 log n)", space: "O(k^2)"}
prerequisites: [divide-and-conquer, bit-manipulation]
related: [euclidean-gcd]
tags: [math, number-theory, matrices]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

To compute 3^16 you do not need 15 multiplications. Square 3 to get 3^2, square again for 3^4, then 3^8, then 3^16. Four steps. Every other exponent is a sum of such powers of two.

## How it works

Write the exponent in binary. 13 is 1101, so 13 = 8 + 4 + 1 and `3^13 = 3^8 * 3^4 * 3^1`.

Go through the bits from the lowest. Keep squaring the base, and multiply it into the result whenever the bit is 1:

| Exponent left | Lowest bit | Result | Base after squaring |
| --- | --- | --- | --- |
| 13 | 1 | 3 | 9 |
| 6 | 0 | 3 | 81 |
| 3 | 1 | 3 * 81 = 243 | 6561 |
| 1 | 1 | 243 * 6561 = 1594323 | |

**Invariant**: result * base^(exponent left) always equals the wanted power. At the end the exponent is 0, so the result is the answer.

**With a modulus**, take the remainder after every multiplication. The numbers then stay small. This is allowed because (a * b) mod m = ((a mod m) * (b mod m)) mod m.

**Matrices.** The method needs only an associative multiplication. Since

```text
| 1 1 | ^n     | F(n+1)  F(n)   |
| 1 0 |     =  | F(n)    F(n-1) |
```

the n-th Fibonacci number takes O(log n) steps. Any linear recurrence with k terms works with a k x k matrix.

## Operations and complexity

| Task | Multiplications |
| --- | --- |
| simple loop | n - 1 |
| fast power | at most 2 * floor(log2 n) + 1 in the version below, plus one unused squaring |
| power of a k x k matrix | O(log n) matrix products of O(k^3) each |

Without a modulus, the numbers themselves grow: 3^n has about 1.58n bits, so each multiplication also becomes slower.

## Implementation

```python
"""Fast powers of numbers and matrices."""


def fast_power(base, exponent, modulus):
    """Return base ** exponent % modulus for exponent >= 0 and modulus >= 1."""
    if exponent < 0:
        raise ValueError("exponent must not be negative")
    result = 1 % modulus  # gives 0 when the modulus is 1
    base %= modulus
    while exponent > 0:
        if exponent & 1:
            result = result * base % modulus
        base = base * base % modulus
        exponent >>= 1
    return result


def multiply(first, second, modulus):
    """Return the product of two matrices, with entries reduced by modulus."""
    columns = list(zip(*second))
    return [[sum(a * b for a, b in zip(row, column)) % modulus for column in columns] for row in first]


def matrix_power(matrix, exponent, modulus):
    """Return a square matrix raised to exponent >= 0, with entries reduced by modulus."""
    size = len(matrix)
    result = [[int(row == column) for column in range(size)] for row in range(size)]  # identity
    while exponent > 0:
        if exponent & 1:
            result = multiply(result, matrix, modulus)
        matrix = multiply(matrix, matrix, modulus)
        exponent >>= 1
    return result


def fibonacci(position, modulus):
    """Return the Fibonacci number at position (0, 1, 1, 2, ...) reduced by modulus."""
    return matrix_power([[1, 1], [1, 0]], position, modulus)[0][1]


assert fast_power(3, 13, 10**9) == 3**13 == 1594323
assert fast_power(2, 10**18, 10**9 + 7) == pow(2, 10**18, 10**9 + 7)
assert fast_power(5, 0, 1) == 0 and fast_power(5, 0, 7) == 1
assert [fibonacci(position, 1000) for position in range(10)] == [0, 1, 1, 2, 3, 5, 8, 13, 21, 34]
```

In real Python code, use `pow(base, exponent, modulus)`.

## Variants

- **Recursive**: `x^n = (x^(n/2))^2`, times x if n is odd. Needs O(log n) stack space.
- **From the highest bit**: square the result, then multiply by the base if the bit is 1.
- **Modular inverse**: for a prime p, a^(p-2) mod p is the inverse of a, if p does not divide a (Fermat's little theorem).
- **Multiplying without overflow**: the same method with doubling and adding instead of squaring and multiplying.
- **Walks in a graph**: the k-th power of the adjacency matrix counts the walks of length k.

## When to use / signals in a problem

- Exponents up to 10^18, or "answer modulo 10^9 + 7".
- A linear recurrence with a very large n.
- Counting combinations modulo a prime, which needs inverses.
- Cryptography: RSA and Diffie-Hellman are built on modular powers.

## Pitfalls

- Overflow before the remainder is taken. In C++ and Java, use 64-bit integers for a 30-bit modulus and 128-bit for more.
- Reducing the exponent by the modulus. For a prime p, the exponent may be reduced modulo p - 1, not p, and only if p does not divide the base.
- Forgetting that x^0 = 1, and that the result is 0 when the modulus is 1.
- Calling the recursive half twice instead of storing it. That makes it O(n) again.
- Security code must not branch on secret bits, because the time taken can reveal the key.

## Notes

For exams, find last digits by looking for a cycle. The last digits of powers of 7 are 7, 9, 3, 1, and then repeat. For 7^100, 100 mod 4 = 0, so the last digit is 1.
