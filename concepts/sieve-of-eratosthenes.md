---
slug: sieve-of-eratosthenes
kind: concept
title: Sieve of Eratosthenes
summary: Finds all primes up to n by crossing out the multiples of each prime, in O(n log log n).
type: algorithm
aliases: [prime sieve, smallest prime factor sieve]
complexity:
  sieve: {time: "O(n log log n)", space: "O(n)"}
  single-check: {time: "O(sqrt n)", space: "O(1)"}
  factorise-with-table: {time: "O(log n)", space: "O(n)"}
prerequisites: [arrays, complexity-analysis]
tags: [math, number-theory]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

Write the numbers from 2 to 30 on paper. Circle 2 and cross out every second number after it. Circle the next number that is left, 3, and cross out every third. Whatever is never crossed out is prime.

## How it works

1. Mark every number from 2 to n as possibly prime.
2. For each p from 2 while p * p <= n: if p is still marked, cross out p * p, p * p + p, and so on.
3. The numbers still marked are the primes.

For n = 30:

| p | Crossed out for the first time |
| --- | --- |
| 2 | 4, 6, 8, ..., 30 |
| 3 | 9, 15, 21, 27 |
| 5 | 25 |

Left over: 2, 3, 5, 7, 11, 13, 17, 19, 23, 29.

**Why start at p squared?** A smaller multiple k * p with k < p has a prime factor smaller than p, so it is already crossed out.

**Why stop at the square root?** If n = a * b, then one of the two is at most sqrt(n). So every non-prime up to n has a prime factor up to sqrt(n).

## Operations and complexity

The work is n/2 + n/3 + n/5 + ... over the primes, which is about n log log n. That is almost linear.

| Task | Time |
| --- | --- |
| all primes up to n | O(n log log n) |
| linear sieve | O(n) |
| check one number by trial division | O(sqrt n) |
| factorise after a smallest-factor sieve | O(log n) per number |

There are about n / ln(n) primes up to n: 168 up to 1,000 and 78,498 up to 1,000,000.

## Implementation

```python
"""Prime sieve, smallest prime factors, and a check for a single number."""


def primes_up_to(limit):
    """Return all primes <= limit in ascending order."""
    if limit < 2:
        return []
    is_prime = bytearray([1]) * (limit + 1)
    is_prime[0] = is_prime[1] = 0
    candidate = 2
    while candidate * candidate <= limit:
        if is_prime[candidate]:
            multiples = range(candidate * candidate, limit + 1, candidate)
            is_prime[multiples.start :: candidate] = bytes(len(multiples))
        candidate += 1
    return [number for number in range(limit + 1) if is_prime[number]]


def smallest_factors(limit):
    """Return a list whose entry n is the smallest prime factor of n (for n >= 2)."""
    factors = list(range(limit + 1))
    for candidate in range(2, limit + 1):
        if candidate * candidate > limit:
            break
        if factors[candidate] == candidate:
            for multiple in range(candidate * candidate, limit + 1, candidate):
                if factors[multiple] == multiple:
                    factors[multiple] = candidate
    return factors


def factorise(number, factors):
    """Return the prime factors of number, smallest first, using a table of smallest factors."""
    result = []
    while number > 1:
        result.append(factors[number])
        number //= factors[number]
    return result


def is_prime_number(number):
    """Return whether one number is prime, by trial division."""
    if number < 2:
        return False
    divisor = 2
    while divisor * divisor <= number:
        if number % divisor == 0:
            return False
        divisor += 1
    return True


assert primes_up_to(30) == [2, 3, 5, 7, 11, 13, 17, 19, 23, 29]
assert len(primes_up_to(1_000_000)) == 78_498
assert factorise(360, smallest_factors(400)) == [2, 2, 2, 3, 3, 5]
assert [number for number in range(31) if is_prime_number(number)] == primes_up_to(30)
```

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>
#include <stdbool.h>

enum { LIMIT = 100 };

/* Marks the composite numbers up to LIMIT and returns how many primes there are. */
int sieve(bool composite[LIMIT + 1]) {
    int primes = 0;
    for (int number = 2; number <= LIMIT; number++) {
        if (composite[number]) continue;
        primes++;
        /* Smaller multiples already have a smaller prime factor. */
        for (int multiple = number * number; multiple <= LIMIT; multiple += number) composite[multiple] = true;
    }
    return primes;
}

int main(void) {
    bool composite[LIMIT + 1] = {false};
    assert(sieve(composite) == 25 && !composite[97] && composite[91]);
    return 0;
}
```

### C++

```cpp
#include <cassert>
#include <numeric>
#include <vector>

/// Returns the smallest prime factor of every number up to limit.
std::vector<int> smallest_factors(int limit) {
    std::vector<int> factor(limit + 1);
    std::iota(factor.begin(), factor.end(), 0);
    for (int prime = 2; prime * prime <= limit; ++prime) {
        if (factor[prime] != prime) continue;
        for (int multiple = prime * prime; multiple <= limit; multiple += prime)
            if (factor[multiple] == multiple) factor[multiple] = prime;
    }
    return factor;
}

/// Returns the prime factors of number (at least 1) in O(log number).
std::vector<int> factorise(int number, const std::vector<int>& factor) {
    std::vector<int> primes;
    for (; number > 1; number /= factor[number]) primes.push_back(factor[number]);
    return primes;
}

int main() {
    const auto factor = smallest_factors(1000);
    assert((factorise(360, factor) == std::vector{2, 2, 2, 3, 3, 5}));
    assert((factorise(997, factor) == std::vector{997}) && factorise(1, factor).empty());
}
```

### C# (.NET)

```csharp
using static Algorithms;

Check(PrimesUpTo(30).SequenceEqual([2, 3, 5, 7, 11, 13, 17, 19, 23, 29]));
Check(PrimesUpTo(1).Count == 0 && PrimesUpTo(100_000).Count == 9592);

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}

static class Algorithms
{
    // Returns all primes up to limit (at least 1).
    public static List<int> PrimesUpTo(int limit)
    {
        var composite = new bool[limit + 1];
        var primes = new List<int>();
        for (var number = 2; number <= limit; number++)
        {
            if (composite[number]) continue;
            primes.Add(number);
            for (var multiple = (long)number * number; multiple <= limit; multiple += number) composite[multiple] = true;
        }
        return primes;
    }
}
```

### Go

```go
package main

import "slices"

// primesUpTo returns all primes up to limit.
func primesUpTo(limit int) []int {
	composite := make([]bool, limit+1)
	var primes []int
	for number := 2; number <= limit; number++ {
		if composite[number] {
			continue
		}
		primes = append(primes, number)
		for multiple := number * number; multiple <= limit; multiple += number {
			composite[multiple] = true
		}
	}
	return primes
}

// check panics when a condition does not hold.
func check(condition bool) {
	if !condition {
		panic("check failed")
	}
}

func main() {
	check(slices.Equal(primesUpTo(30), []int{2, 3, 5, 7, 11, 13, 17, 19, 23, 29}))
	check(len(primesUpTo(100_000)) == 9592)
}
```

### Java

```java
import java.util.*;

public class Main {
    /** Returns all primes up to limit, using one bit per number. */
    static BitSet primesUpTo(int limit) {
        BitSet primes = new BitSet(limit + 1);
        if (limit >= 2) primes.set(2, limit + 1);
        for (int prime = 2; (long) prime * prime <= limit; prime = primes.nextSetBit(prime + 1)) {
            for (int multiple = prime * prime; multiple <= limit; multiple += prime) primes.clear(multiple);
        }
        return primes;
    }

    /** Throws when a condition does not hold. */
    static void check(boolean condition) {
        if (!condition) throw new AssertionError("check failed");
    }

    public static void main(String[] args) {
        check(primesUpTo(30).toString().equals("{2, 3, 5, 7, 11, 13, 17, 19, 23, 29}"));
        check(primesUpTo(1).isEmpty() && primesUpTo(100_000).cardinality() == 9592);
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';

/** Returns all primes up to limit. */
function primesUpTo(limit) {
  const composite = new Uint8Array(limit + 1); // one byte per number
  const primes = [];
  for (let number = 2; number <= limit; number += 1) {
    if (composite[number]) continue;
    primes.push(number);
    for (let multiple = number * number; multiple <= limit; multiple += number) composite[multiple] = 1;
  }
  return primes;
}

assert.deepEqual(primesUpTo(30), [2, 3, 5, 7, 11, 13, 17, 19, 23, 29]);
assert.equal(primesUpTo(100_000).length, 9592);
```

### Rust

```rust
/// Returns all primes up to limit.
fn primes_up_to(limit: usize) -> Vec<usize> {
    let mut composite = vec![false; limit + 1];
    let mut primes = Vec::new();
    for number in 2..=limit {
        if composite[number] {
            continue;
        }
        primes.push(number);
        for multiple in (number * number..=limit).step_by(number) {
            composite[multiple] = true;
        }
    }
    primes
}

fn main() {
    assert_eq!(primes_up_to(30), [2, 3, 5, 7, 11, 13, 17, 19, 23, 29]);
    assert_eq!(primes_up_to(100_000).len(), 9592);
}
```

## Variants

- **Segmented sieve**: handles a range [low, high] with large numbers. Sieve the primes up to sqrt(high), then cross out their multiples in blocks. Memory O(sqrt(high) + block).
- **Linear sieve**: crosses out each number exactly once, by its smallest prime factor.
- **Odd numbers only**: half the memory and faster.
- **Function sieves**: the same loops compute the number of divisors or Euler's phi for all numbers.
- **Miller-Rabin**: tests one very large number quickly.

## When to use / signals in a problem

- Many prime questions with numbers up to about 10^7.
- Factorising many numbers.
- For one number up to about 10^12, trial division is enough.
- Primes in a short range of large numbers: segmented sieve.

## Pitfalls

- Treating 0 and 1 as primes.
- Overflow of `p * p` in 32-bit integers when p is large.
- Using `candidate <= limit` with multiples starting at 2 * candidate: correct, but does more work.
- Memory: a list of 10^8 Python objects needs close to 1 GB. Use `bytearray`.

## Notes

If n = p1^a1 * p2^a2 * ..., the number of divisors is (a1 + 1)(a2 + 1)... For 360 = 2^3 * 3^2 * 5 this is 4 * 3 * 2 = 24. Euler's phi is n(1 - 1/p1)(1 - 1/p2)..., which gives 96 for 360.
