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

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>
#include <stdint.h>

/* Returns base^exponent % modulus; the modulus must be below 2^32 so that products fit. */
uint64_t fast_power(uint64_t base, uint64_t exponent, uint64_t modulus) {
    uint64_t result = 1 % modulus;
    for (base %= modulus; exponent > 0; exponent >>= 1) {
        if (exponent & 1) result = result * base % modulus; /* this bit of the exponent counts */
        base = base * base % modulus;
    }
    return result;
}

int main(void) {
    assert(fast_power(3, 13, 1000) == 323 && fast_power(5, 0, 7) == 1 && fast_power(5, 0, 1) == 0);
    assert(fast_power(2, 1000000006, 1000000007) == 1); /* Fermat's little theorem */
    return 0;
}
```

### C++

```cpp
#include <array>
#include <cassert>
#include <cstdint>

using Matrix = std::array<std::array<std::uint64_t, 2>, 2>;

/// Returns the product of two 2 x 2 matrices modulo modulus (below 2^31).
Matrix multiply(const Matrix& first, const Matrix& second, std::uint64_t modulus) {
    Matrix product{};
    for (int row = 0; row < 2; ++row)
        for (int column = 0; column < 2; ++column)
            product[row][column] =
                (first[row][0] * second[0][column] + first[row][1] * second[1][column]) % modulus;
    return product;
}

/// Returns the Fibonacci number modulo modulus in O(log position).
std::uint64_t fibonacci(std::uint64_t position, std::uint64_t modulus) {
    Matrix result{{{1, 0}, {0, 1}}}, power{{{1, 1}, {1, 0}}};
    for (; position > 0; position >>= 1) {
        if (position & 1) result = multiply(result, power, modulus);
        power = multiply(power, power, modulus);
    }
    return result[0][1] % modulus;
}

int main() {
    assert(fibonacci(10, 1'000'000'007) == 55 && fibonacci(0, 1'000'000'007) == 0);
    assert(fibonacci(100, 1'000'000'007) == 687995182);
}
```

### C# (.NET)

```csharp
using static Algorithms;

Check(FastPower(3, 13, 1000) == 323 && FastPower(5, 0, 1) == 0);
Check(System.Numerics.BigInteger.ModPow(3, 13, 1000) == 323); // the library version

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}

static class Algorithms
{
    // Returns number^exponent % modulus; the modulus must be below 2^31 so that products fit.
    public static long FastPower(long number, long exponent, long modulus)
    {
        var result = 1 % modulus;
        for (number %= modulus; exponent > 0; exponent >>= 1)
        {
            if ((exponent & 1) == 1) result = result * number % modulus;
            number = number * number % modulus;
        }
        return result;
    }
}
```

### Go

```go
package main

// fastPower returns base^exponent % modulus; the modulus must be below 2^31 so that products fit.
func fastPower(base, exponent, modulus int) int {
	result := 1 % modulus
	for base %= modulus; exponent > 0; exponent >>= 1 {
		if exponent&1 == 1 {
			result = result * base % modulus
		}
		base = base * base % modulus
	}
	return result
}

// check panics when a condition does not hold.
func check(condition bool) {
	if !condition {
		panic("check failed")
	}
}

func main() {
	check(fastPower(3, 13, 1000) == 323 && fastPower(5, 0, 1) == 0)
	check(fastPower(2, 1_000_000_006, 1_000_000_007) == 1)
}
```

### Java

```java
public class Main {
    /** Returns base^exponent % modulus; the modulus must be below 2^31 so that products fit. */
    static long fastPower(long base, long exponent, long modulus) {
        long result = 1 % modulus;
        for (base %= modulus; exponent > 0; exponent >>= 1) {
            if ((exponent & 1) == 1) result = result * base % modulus;
            base = base * base % modulus;
        }
        return result;
    }

    /** Throws when a condition does not hold. */
    static void check(boolean condition) {
        if (!condition) throw new AssertionError("check failed");
    }

    public static void main(String[] args) {
        check(fastPower(3, 13, 1000) == 323 && fastPower(5, 0, 1) == 0);
        check(fastPower(2, 1_000_000_006, 1_000_000_007) == 1);
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';

/** Returns base^exponent % modulus for BigInts, which never overflow. */
function fastPower(base, exponent, modulus) {
  let result = 1n % modulus;
  base %= modulus;
  for (; exponent > 0n; exponent >>= 1n) {
    if (exponent & 1n) result = (result * base) % modulus;
    base = (base * base) % modulus;
  }
  return result;
}

assert.equal(fastPower(3n, 13n, 1000n), 323n);
assert.equal(fastPower(2n, 1_000_000_006n, 1_000_000_007n), 1n);
```

### Rust

```rust
/// Returns base^exponent % modulus; the u128 products cannot overflow.
fn fast_power(base: u64, mut exponent: u64, modulus: u64) -> u64 {
    let modulus = u128::from(modulus);
    let (mut base, mut result) = (u128::from(base) % modulus, 1 % modulus);
    while exponent > 0 {
        if exponent & 1 == 1 {
            result = result * base % modulus;
        }
        base = base * base % modulus;
        exponent >>= 1;
    }
    result as u64 // below modulus, so it fits
}

fn main() {
    assert_eq!((fast_power(3, 13, 1000), fast_power(5, 0, 1)), (323, 0));
    assert_eq!(fast_power(2, 1_000_000_006, 1_000_000_007), 1);
}
```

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
