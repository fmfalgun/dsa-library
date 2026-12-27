---
slug: bit-manipulation
kind: concept
title: Bit manipulation
summary: Works directly on the binary digits of integers with AND, OR, XOR and shifts, for compact sets and fast tricks.
type: technique
aliases: [bitwise operations, bit tricks, bitmask]
complexity:
  single-operation: {time: "O(1)", space: "O(1)"}
  count-set-bits: {time: "O(set bits)", space: "O(1)"}
  all-subsets: {time: "O(2^n)", space: "O(1)"}
prerequisites: [complexity-analysis]
tags: [bit-manipulation, math]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

An integer is a row of switches, each on or off. One machine instruction can change or compare all 64 switches at once. So a single number can represent a whole set of small items.

## How it works

| Operator | Result bit is 1 when | 12 and 10 (1100, 1010) |
| --- | --- | --- |
| AND `&` | both are 1 | 1000 = 8 |
| OR | at least one is 1 | 1110 = 14 |
| XOR `^` | they are different | 0110 = 6 |
| NOT `~` | the bit is 0 | ~12 = -13 |
| left shift `<<` | moves left, multiplies by 2 per step | 12 << 1 = 24 |
| right shift `>>` | moves right, divides by 2 per step, rounding down | 12 >> 1 = 6 |

**Two's complement** stores negative numbers: -x is `~x + 1`. With w bits, the range is -2^(w-1) to 2^(w-1) - 1.

**Standard tricks**, with bit positions counted from 0:

```text
x >> i & 1          read bit i
x | 1 << i          turn bit i on
x & ~(1 << i)       turn bit i off
x ^ 1 << i          flip bit i
x & -x              lowest set bit alone
x & (x - 1)         remove the lowest set bit
x > 0 and x & (x - 1) == 0      is x a power of two?
(1 << n) - 1        the n lowest bits all on
```

**Why `x & (x - 1)` removes the lowest set bit.** Subtracting 1 turns that bit off and turns all the zeros below it on. The higher bits do not change. The AND removes everything from that bit down.

**XOR rules**: `x ^ x = 0`, `x ^ 0 = x`, and the order does not matter. So pairs cancel out.

**Numbers as sets.** Bit i says whether item i is in the set. Union is OR, intersection is AND, and difference is `a & ~b`.

## Operations and complexity

| Task | Time |
| --- | --- |
| any single operation on a machine word | O(1) |
| count set bits by removing the lowest | O(number of set bits) |
| go through all subsets of n items | O(2^n) |
| go through all submasks of all masks | O(3^n) |

The last one is 3^n because each item is in one of three states: not in the mask, in the mask only, or in both.

## Implementation

```python
"""Common bit techniques."""

from functools import reduce
from operator import xor


def count_set_bits(number):
    """Return how many bits are 1 in a non-negative number."""
    count = 0
    while number:
        number &= number - 1  # remove the lowest set bit
        count += 1
    return count


def is_power_of_two(number):
    """Return whether number is 1, 2, 4, 8 and so on."""
    return number > 0 and number & (number - 1) == 0


def find_single(numbers):
    """Return the value that appears once when every other value appears twice."""
    return reduce(xor, numbers, 0)


def find_two_singles(numbers):
    """Return, in ascending order, the two values that appear once; others appear twice."""
    both = reduce(xor, numbers, 0)
    differing_bit = both & -both  # a bit in which the two values differ
    first = reduce(xor, (number for number in numbers if number & differing_bit), 0)
    return tuple(sorted((first, both ^ first)))


def submasks(mask):
    """Yield every submask of mask, from mask itself down to 0."""
    current = mask
    while True:
        yield current
        if current == 0:
            return
        current = (current - 1) & mask


assert count_set_bits(13) == 3 == (13).bit_count()
assert is_power_of_two(64) and not is_power_of_two(0) and not is_power_of_two(12)
assert find_single([4, 1, 2, 1, 2]) == 4
assert find_two_singles([1, 2, 1, 3, 2, 5]) == (3, 5)
assert list(submasks(0b101)) == [0b101, 0b100, 0b001, 0b000]
assert (12 & 10, 12 | 10, 12 ^ 10, ~12) == (8, 14, 6, -13)
```

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>
#include <stdbool.h>
#include <stddef.h>

/* Counts the set bits; each round removes the lowest one. */
int count_set_bits(unsigned number) {
    int count = 0;
    for (; number != 0; number &= number - 1) count++;
    return count;
}

/* Returns whether exactly one bit is set. */
bool is_power_of_two(unsigned number) { return number != 0 && (number & (number - 1)) == 0; }

/* Returns the only item without a partner: pairs cancel out under XOR. */
int find_single(const int *numbers, size_t count) {
    int left = 0;
    for (size_t index = 0; index < count; index++) left ^= numbers[index];
    return left;
}

int main(void) {
    int numbers[] = {4, 1, 2, 1, 2};
    assert(count_set_bits(13) == 3 && is_power_of_two(64) && !is_power_of_two(0) && !is_power_of_two(6));
    assert(find_single(numbers, 5) == 4);
    unsigned flags = 0;
    flags |= 1u << 3;  /* set bit 3 */
    flags ^= 1u << 0;  /* toggle bit 0 */
    flags &= ~(1u << 3); /* clear bit 3 */
    assert(flags == 1);
    return 0;
}
```

### C++

```cpp
#include <algorithm>
#include <bit>
#include <cassert>
#include <utility>
#include <vector>

/// Returns the two items without a partner.
std::pair<int, int> find_two_singles(const std::vector<int>& numbers) {
    unsigned both = 0, first = 0;
    for (int number : numbers) both ^= static_cast<unsigned>(number);
    const unsigned differing = both & -both;  // the lowest bit in which the two differ
    for (int number : numbers)
        if (static_cast<unsigned>(number) & differing) first ^= static_cast<unsigned>(number);
    return {static_cast<int>(first), static_cast<int>(both ^ first)};
}

/// Returns all submasks of mask, from mask down to 0.
std::vector<unsigned> submasks(unsigned mask) {
    std::vector<unsigned> found{mask};
    while (found.back() != 0) found.push_back((found.back() - 1) & mask);
    return found;
}

int main() {
    auto [first, second] = find_two_singles({1, 2, 1, 3, 2, 5});
    assert(std::min(first, second) == 3 && std::max(first, second) == 5);
    assert((submasks(0b101) == std::vector<unsigned>{0b101, 0b100, 0b001, 0}));
    assert(std::popcount(13u) == 3);  // the library version of counting bits
}
```

### C# (.NET)

```csharp
using static Algorithms;

Check(CountSetBits(13) == 3 && IsPowerOfTwo(64) && !IsPowerOfTwo(0) && !IsPowerOfTwo(6));
Check(FindSingle([4, 1, 2, 1, 2]) == 4);
Check((13 & -13) == 1 && (-8 >> 1) == -4 && (-8 >>> 28) == 15); // >>> fills with zeros

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}

static class Algorithms
{
    // Counts the set bits; each round removes the lowest one.
    public static int CountSetBits(uint number)
    {
        var count = 0;
        for (; number != 0; number &= number - 1) count++;
        return count;
    }

    // Returns whether exactly one bit is set.
    public static bool IsPowerOfTwo(int number) => number > 0 && (number & (number - 1)) == 0;

    // Returns the only item without a partner: pairs cancel out under XOR.
    public static int FindSingle(int[] numbers) => numbers.Aggregate(0, (left, number) => left ^ number);
}
```

### Go

```go
package main

import "math/bits"

// countSetBits removes the lowest set bit in each round.
func countSetBits(number uint) int {
	count := 0
	for ; number != 0; number &= number - 1 {
		count++
	}
	return count
}

// findSingle returns the only item without a partner: pairs cancel out under XOR.
func findSingle(numbers []int) int {
	left := 0
	for _, number := range numbers {
		left ^= number
	}
	return left
}

// check panics when a condition does not hold.
func check(condition bool) {
	if !condition {
		panic("check failed")
	}
}

func main() {
	check(countSetBits(13) == 3 && bits.OnesCount(13) == 3)
	check(findSingle([]int{4, 1, 2, 1, 2}) == 4)
	flags := 0b1111
	flags &^= 0b0100 // "and not" clears bits; Go has its own operator for it
	check(flags == 0b1011)
}
```

### Java

```java
public class Main {
    /** Counts the set bits; each round removes the lowest one. */
    static int countSetBits(int number) {
        int count = 0;
        for (; number != 0; number &= number - 1) count++;
        return count;
    }

    /** Returns the only item without a partner: pairs cancel out under XOR. */
    static int findSingle(int[] numbers) {
        int left = 0;
        for (int number : numbers) left ^= number;
        return left;
    }

    /** Throws when a condition does not hold. */
    static void check(boolean condition) {
        if (!condition) throw new AssertionError("check failed");
    }

    public static void main(String[] args) {
        check(countSetBits(13) == 3 && countSetBits(-1) == 32 && Integer.bitCount(13) == 3);
        check(findSingle(new int[] {4, 1, 2, 1, 2}) == 4);
        check(-8 >> 1 == -4 && -8 >>> 28 == 15); // >>> fills with zeros
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';

/** Counts the set bits of a 32-bit number; each round removes the lowest one. */
function countSetBits(number) {
  let count = 0;
  for (let left = number; left !== 0; left &= left - 1) count += 1;
  return count;
}

/** Returns the only item without a partner: pairs cancel out under XOR. */
const findSingle = (numbers) => numbers.reduce((left, number) => left ^ number, 0);

assert.equal(countSetBits(13), 3);
assert.equal(countSetBits(-1), 32);
assert.equal(findSingle([4, 1, 2, 1, 2]), 4);
assert.equal(1 << 31, -2147483648); // bit operators work on signed 32-bit numbers
assert.equal((1 << 31) >>> 0, 2147483648); // >>> 0 gives the unsigned value
assert.equal(1n << 40n, 1099511627776n); // BigInt has no such limit
```

### Rust

```rust
/// Counts the set bits; each round removes the lowest one.
fn count_set_bits(mut number: u32) -> u32 {
    let mut count = 0;
    while number != 0 {
        number &= number - 1;
        count += 1;
    }
    count
}

/// Returns the only item without a partner: pairs cancel out under XOR.
fn find_single(numbers: &[i32]) -> i32 {
    numbers.iter().fold(0, |left, number| left ^ number)
}

fn main() {
    assert_eq!(count_set_bits(13), 13u32.count_ones());
    assert_eq!(find_single(&[4, 1, 2, 1, 2]), 4);
    assert!(64u32.is_power_of_two() && !6u32.is_power_of_two());
    assert_eq!(!0b1010u8, 0b1111_0101); // "not" is written ! and not ~
}
```

## Variants

- **Bitmask DP**: the state is a set of used items, as in the travelling salesman problem, O(n^2 * 2^n).
- **Bitset**: arrays of words that process 64 items at a time.
- **Gray code**: `i ^ (i >> 1)` lists all patterns so that neighbours differ in one bit.
- **XOR prefix**: the XOR of a range is `prefix[right] ^ prefix[left]`.
- **Real uses**: file permissions, network masks, flags in protocols, cryptography.

## When to use / signals in a problem

- "Every number appears twice except one."
- Sets of up to about 20 items, where all subsets can be tried.
- Constant extra space is required.
- Powers of two, parity, or maximum XOR.

## Pitfalls

- Precedence in C, C++, Java and JavaScript: `x & 1 == 0` means `x & (1 == 0)`. Use brackets. Python reads it as `(x & 1) == 0`.
- Shifting by the word size or more, or shifting into the sign bit, is undefined for signed integers in C.
- `1 << 40` overflows a 32-bit int. Use `1LL << 40` in C++ and `1L << 40` in Java.
- JavaScript turns numbers into 32 bits for bit operations.
- Python integers have no fixed size, so `~x` is negative. Use `~x & 0xFFFFFFFF` for a 32-bit result.
- Right-shifting negative numbers rounds down, but division in C and Java rounds towards zero: -3 >> 1 is -2, and -3 / 2 is -1.

## Notes

`a + b = (a ^ b) + 2 * (a & b)`: XOR adds without carrying, and AND finds the carries. Also `a | b = (a ^ b) + (a & b)`. Both are useful for exam questions on sums and XOR.
