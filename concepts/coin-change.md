---
slug: coin-change
kind: concept
title: Coin change
summary: Find the fewest coins (or the number of ways) that make a target amount from given denominations.
type: algorithm
aliases: [minimum coins]
prerequisites: [dynamic-programming]
related: [greedy]
complexity:
  min-coins-dp: {time: "O(amount * coins)", space: "O(amount)"}
tags: [dynamic-programming, greedy]
status: draft
show_on: [portfolio]
created: 2026-11-18
updated: 2026-12-27
---

## Intuition

The best way to make `x` ends with some coin `c`, and before that coin you were making `x - c` in the best possible way.

## How it works

**Fewest coins.** `best[0] = 0`. For each amount x from 1 to the target, `best[x] = 1 + min(best[x - c])` over all coins c <= x for which x - c can be made.

With coins 1, 3, 4:

| Amount | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| fewest coins | 0 | 1 | 2 | 1 | 1 | 2 | 2 |

For 6 the choices are 1 + best[5] = 3, 1 + best[3] = 2 and 1 + best[2] = 3. The best is 3 + 3. Greedy would take 4 + 1 + 1, which is three coins.

**Number of ways.** `ways[0] = 1`, and `ways[x] += ways[x - c]`. The order of the loops decides what is counted:

| Outer loop | Counts | Ways to make 3 with coins 1 and 2 |
| --- | --- | --- |
| coins | combinations | 1+1+1, 1+2: 2 ways |
| amounts | ordered sequences | 1+1+1, 1+2, 2+1: 3 ways |

With the coins outside, all uses of one coin are decided before the next coin, so each combination has only one order.

## Operations and complexity

| Task | Time | Space |
| --- | --- | --- |
| fewest coins | O(amount * coins) | O(amount) |
| number of ways | O(amount * coins) | O(amount) |
| greedy, only for suitable coin systems | O(coins) after sorting | O(1) |

This is pseudo-polynomial: it depends on the value of the amount, not on its number of digits.

## Implementation

```python
"""Coin change: fewest coins, the coins themselves, and the number of ways."""

import math


def fewest_coins(coins, amount):
    """Return a shortest list of coins that adds up to amount, or None if impossible."""
    best = [0] + [math.inf] * amount
    last_coin = [None] * (amount + 1)
    for total in range(1, amount + 1):
        for coin in coins:
            if coin <= total and best[total - coin] + 1 < best[total]:
                best[total] = best[total - coin] + 1
                last_coin[total] = coin
    if best[amount] == math.inf:
        return None
    chosen = []
    while amount > 0:
        chosen.append(last_coin[amount])
        amount -= last_coin[amount]
    return chosen


def count_combinations(coins, amount):
    """Return the number of ways to make amount when the order does not matter."""
    ways = [1] + [0] * amount
    for coin in coins:
        for total in range(coin, amount + 1):
            ways[total] += ways[total - coin]
    return ways[amount]


def count_sequences(coins, amount):
    """Return the number of ways to make amount when the order matters."""
    ways = [1] + [0] * amount
    for total in range(1, amount + 1):
        ways[total] = sum(ways[total - coin] for coin in coins if coin <= total)
    return ways[amount]


assert fewest_coins([1, 3, 4], 6) == [3, 3]
assert fewest_coins([2], 3) is None and fewest_coins([2], 0) == []
assert count_combinations([1, 2], 3) == 2 and count_sequences([1, 2], 3) == 3
assert count_combinations([1, 2, 5], 5) == 4
```

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>
#include <limits.h>

enum { MAX_AMOUNT = 1000 };

/* Returns the fewest coins that add up to amount, or -1 if impossible. */
int fewest_coins(const int *coins, int coin_count, int amount) {
    int fewest[MAX_AMOUNT + 1] = {0};
    for (int target = 1; target <= amount; target++) {
        fewest[target] = INT_MAX;
        for (int index = 0; index < coin_count; index++) {
            if (coins[index] > target || fewest[target - coins[index]] == INT_MAX) continue;
            int candidate = fewest[target - coins[index]] + 1;
            if (candidate < fewest[target]) fewest[target] = candidate;
        }
    }
    return fewest[amount] == INT_MAX ? -1 : fewest[amount];
}

/* Returns the number of ways to pay amount when the order of coins does not matter. */
long long count_combinations(const int *coins, int coin_count, int amount) {
    long long ways[MAX_AMOUNT + 1] = {1};
    for (int index = 0; index < coin_count; index++) /* coins outside: each set counts once */
        for (int target = coins[index]; target <= amount; target++) ways[target] += ways[target - coins[index]];
    return ways[amount];
}

int main(void) {
    int coins[] = {1, 3, 4}, twos[] = {2}, change[] = {1, 2, 5};
    assert(fewest_coins(coins, 3, 6) == 2 && fewest_coins(twos, 1, 3) == -1);
    assert(count_combinations(change, 3, 5) == 4);
    return 0;
}
```

### C++

```cpp
#include <algorithm>
#include <cassert>
#include <optional>
#include <vector>

/// Returns the fewest coins that add up to amount, or nothing if impossible.
std::optional<int> fewest_coins(const std::vector<int>& coins, int amount) {
    const int impossible = amount + 1;
    std::vector<int> fewest(amount + 1, impossible);
    fewest[0] = 0;
    for (int target = 1; target <= amount; ++target)
        for (int coin : coins)
            if (coin <= target) fewest[target] = std::min(fewest[target], fewest[target - coin] + 1);
    if (fewest[amount] == impossible) return std::nullopt;
    return fewest[amount];
}

/// Returns the number of ways to pay amount when the order of coins does not matter.
long long count_combinations(const std::vector<int>& coins, int amount) {
    std::vector<long long> ways(amount + 1);
    ways[0] = 1;
    for (int coin : coins)  // coins outside: each set counts once
        for (int target = coin; target <= amount; ++target) ways[target] += ways[target - coin];
    return ways[amount];
}

int main() {
    assert(fewest_coins({1, 3, 4}, 6) == 2 && !fewest_coins({2}, 3));
    assert(count_combinations({1, 2, 5}, 5) == 4);
}
```

### C# (.NET)

```csharp
using static Algorithms;

Check(FewestCoins([1, 3, 4], 6) == 2 && FewestCoins([2], 3) == null && FewestCoins([2], 0) == 0);
Check(CountCombinations([1, 2, 5], 5) == 4);

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}

static class Algorithms
{
    // Returns the fewest coins that add up to amount, or null if impossible.
    public static int? FewestCoins(int[] coins, int amount)
    {
        var fewest = new int[amount + 1];
        for (var target = 1; target <= amount; target++)
        {
            fewest[target] = amount + 1; // stands for impossible
            foreach (var coin in coins.Where(coin => coin <= target))
                fewest[target] = Math.Min(fewest[target], fewest[target - coin] + 1);
        }
        return fewest[amount] > amount ? null : fewest[amount];
    }

    // Returns the number of ways to pay amount when the order of coins does not matter.
    public static long CountCombinations(int[] coins, int amount)
    {
        var ways = new long[amount + 1];
        ways[0] = 1;
        foreach (var coin in coins) // coins outside: each set counts once
            for (var target = coin; target <= amount; target++) ways[target] += ways[target - coin];
        return ways[amount];
    }
}
```

### Go

```go
package main

// fewestCoins returns the fewest coins that add up to amount, or -1 if impossible.
func fewestCoins(coins []int, amount int) int {
	fewest := make([]int, amount+1)
	for target := 1; target <= amount; target++ {
		fewest[target] = amount + 1 // stands for impossible
		for _, coin := range coins {
			if coin <= target {
				fewest[target] = min(fewest[target], fewest[target-coin]+1)
			}
		}
	}
	if fewest[amount] > amount {
		return -1
	}
	return fewest[amount]
}

// countCombinations returns the number of ways to pay amount, ignoring the order of coins.
func countCombinations(coins []int, amount int) int {
	ways := make([]int, amount+1)
	ways[0] = 1
	for _, coin := range coins { // coins outside: each set counts once
		for target := coin; target <= amount; target++ {
			ways[target] += ways[target-coin]
		}
	}
	return ways[amount]
}

// check panics when a condition does not hold.
func check(condition bool) {
	if !condition {
		panic("check failed")
	}
}

func main() {
	check(fewestCoins([]int{1, 3, 4}, 6) == 2 && fewestCoins([]int{2}, 3) == -1)
	check(countCombinations([]int{1, 2, 5}, 5) == 4)
}
```

### Java

```java
public class Main {
    /** Returns the fewest coins that add up to amount, or -1 if impossible. */
    static int fewestCoins(int[] coins, int amount) {
        int[] fewest = new int[amount + 1];
        for (int target = 1; target <= amount; target++) {
            fewest[target] = amount + 1; // stands for impossible
            for (int coin : coins) {
                if (coin <= target) fewest[target] = Math.min(fewest[target], fewest[target - coin] + 1);
            }
        }
        return fewest[amount] > amount ? -1 : fewest[amount];
    }

    /** Returns the number of ways to pay amount when the order of coins does not matter. */
    static long countCombinations(int[] coins, int amount) {
        long[] ways = new long[amount + 1];
        ways[0] = 1;
        for (int coin : coins) { // coins outside: each set counts once
            for (int target = coin; target <= amount; target++) ways[target] += ways[target - coin];
        }
        return ways[amount];
    }

    /** Throws when a condition does not hold. */
    static void check(boolean condition) {
        if (!condition) throw new AssertionError("check failed");
    }

    public static void main(String[] args) {
        check(fewestCoins(new int[] {1, 3, 4}, 6) == 2 && fewestCoins(new int[] {2}, 3) == -1);
        check(countCombinations(new int[] {1, 2, 5}, 5) == 4);
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';

/** Returns the fewest coins that add up to amount, or Infinity if impossible. */
function fewestCoins(coins, amount) {
  const fewest = [0];
  for (let target = 1; target <= amount; target += 1) {
    const options = coins.filter((coin) => coin <= target).map((coin) => fewest[target - coin] + 1);
    fewest[target] = Math.min(...options); // Math.min() without options is Infinity
  }
  return fewest[amount];
}

/** Returns the number of ways to pay amount when the order of coins does not matter. */
function countCombinations(coins, amount) {
  const ways = [1, ...new Array(amount).fill(0)];
  for (const coin of coins) { // coins outside: each set counts once
    for (let target = coin; target <= amount; target += 1) ways[target] += ways[target - coin];
  }
  return ways[amount];
}

assert.equal(fewestCoins([1, 3, 4], 6), 2);
assert.equal(fewestCoins([2], 3), Infinity);
assert.equal(countCombinations([1, 2, 5], 5), 4);
```

### Rust

```rust
/// Returns the fewest coins that add up to amount, or None if impossible.
fn fewest_coins(coins: &[usize], amount: usize) -> Option<u32> {
    let mut fewest = vec![None; amount + 1];
    fewest[0] = Some(0);
    for target in 1..=amount {
        fewest[target] = coins
            .iter()
            .filter(|&&coin| coin <= target)
            .filter_map(|&coin| fewest[target - coin])
            .min()
            .map(|count: u32| count + 1);
    }
    fewest[amount]
}

/// Returns the number of ways to pay amount when the order of coins does not matter.
fn count_combinations(coins: &[usize], amount: usize) -> u64 {
    let mut ways = vec![0; amount + 1];
    ways[0] = 1;
    for &coin in coins {
        for target in coin..=amount {
            ways[target] += ways[target - coin];
        }
    }
    ways[amount]
}

fn main() {
    assert_eq!(fewest_coins(&[1, 3, 4], 6), Some(2));
    assert_eq!(fewest_coins(&[2], 3), None);
    assert_eq!(count_combinations(&[1, 2, 5], 5), 4);
}
```

## Variants

- **Each coin once**: this is 0/1 knapsack. Go through the amounts from high to low.
- **Limited number of each coin**: bounded knapsack.
- **Climbing stairs**: ordered sequences with the step sizes as coins.
- **Perfect squares**: the coins are 1, 4, 9, 16 and so on.
- **As a graph**: amounts are vertices and coins are edges of cost 1, so BFS also finds the fewest coins.

## When to use / signals in a problem

A target built from unlimited items of fixed sizes.

## Pitfalls

- Using greedy for any coin system. It works for systems such as 1, 5, 10, 25, but not for 1, 3, 4.
- The wrong loop order when counting.
- Returning infinity instead of reporting that the amount cannot be made.
- Forgetting `ways[0] = 1`: there is exactly one way to make nothing.
- Adding 1 to a "largest integer" marker, which overflows in C++ and Java.

## Notes

The fewest coins version is the unbounded knapsack with a minimum instead of a maximum. The discussion on why greedy fails for coin change covers the greedy question in detail.
