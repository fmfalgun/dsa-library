---
slug: greedy
kind: concept
title: Greedy algorithms
summary: Build a solution by repeatedly taking the locally best choice, valid only when that choice is provably safe.
type: paradigm
aliases: [greedy approach, greedy choice]
tags: [greedy, proofs]
status: draft
show_on: [portfolio]
created: 2026-11-18
updated: 2026-12-27
---

## Intuition

At each step commit to the choice that looks best right now and never revisit it. It is fast and simple, but only correct when a local best is always part of some global best.

## How it works

1. Find a rule that ranks the choices.
2. Take the best choice that is still allowed.
3. Never undo it. Repeat on what is left.

**Two properties make it correct**

- **Greedy choice property**: some best solution starts with the greedy choice.
- **Optimal substructure**: after that choice, the rest is a smaller problem of the same kind.

**Exchange argument**, the usual proof: take any best solution. Show that swapping its first difference for the greedy choice does not make it worse. Repeat until it is the greedy solution.

**Stays ahead**, the other common proof: show that after each step, greedy is at least as good as any other solution at that point.

**Worked example: jump game.** Each number is the longest jump from that position. Can you reach the end, and in how few jumps? For `[2, 3, 1, 1, 4]`: with one jump you can reach up to position 2. From positions 1 and 2, you can reach up to position 4. So 2 jumps are enough. Only the farthest reachable position matters, never which exact path was used.

## Operations and complexity

| Algorithm | Greedy rule | Time |
| --- | --- | --- |
| activity selection | earliest end | O(n log n) |
| fractional knapsack | highest value per weight | O(n log n) |
| Huffman coding | join the two rarest | O(k log k) |
| Kruskal | lightest edge that closes no cycle | O(E log E) |
| Prim | lightest edge that leaves the tree | O(E log V) |
| Dijkstra | closest unsettled vertex | O((V + E) log V) |
| jump game | farthest reach | O(n) |

The cost is usually a sort or a heap. The choices themselves are cheap.

## Implementation

```python
"""Two linear greedy algorithms, and a brute-force check of one of them."""

import math


def fewest_jumps(longest_jumps):
    """Return the fewest jumps from the first to the last position, or None if unreachable."""
    jumps = current_end = farthest = 0
    for position, longest in enumerate(longest_jumps[:-1]):
        farthest = max(farthest, position + longest)
        if position == current_end:  # everything reachable with this many jumps is used up
            if farthest == position:
                return None
            jumps += 1
            current_end = farthest
    return jumps


def children_content(needs, cookies):
    """Return how many children can get one cookie at least as large as their need."""
    waiting = sorted(needs)
    satisfied = 0
    for cookie in sorted(cookies):
        if satisfied < len(waiting) and cookie >= waiting[satisfied]:
            satisfied += 1
    return satisfied


def fewest_jumps_checked(longest_jumps):
    """Return the same answer as fewest_jumps by trying every jump, in O(n^2)."""
    best = [0] + [math.inf] * (len(longest_jumps) - 1)
    for position, longest in enumerate(longest_jumps):
        for target in range(position + 1, min(position + longest, len(best) - 1) + 1):
            best[target] = min(best[target], best[position] + 1)
    return None if best[-1] == math.inf else best[-1]


for sample in ([2, 3, 1, 1, 4], [3, 2, 1, 0, 4], [0], [1, 1, 1], [5, 0, 0, 0]):
    assert fewest_jumps(sample) == fewest_jumps_checked(sample)
assert fewest_jumps([2, 3, 1, 1, 4]) == 2
assert children_content([1, 2, 3], [1, 1]) == 1
```

Comparing with a slow but certain solution on small inputs, as done here, is the quickest way to find out that a greedy rule is wrong.

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>

/* Returns the fewest jumps to the last place, or -1 if it cannot be reached. */
int fewest_jumps(const int *longest_jumps, int count) {
    int jumps = 0, reach = 0, farthest = 0; /* reach: the limit with the jumps so far */
    for (int place = 0; place < count - 1; place++) {
        if (place + longest_jumps[place] > farthest) farthest = place + longest_jumps[place];
        if (place < reach) continue;
        if (farthest == place) return -1;
        jumps++;
        reach = farthest;
    }
    return jumps;
}

int main(void) {
    int jumps[] = {2, 3, 1, 1, 4}, stuck[] = {1, 0, 2};
    assert(fewest_jumps(jumps, 5) == 2 && fewest_jumps(jumps, 1) == 0);
    assert(fewest_jumps(stuck, 3) == -1);
    return 0;
}
```

### C++

```cpp
#include <algorithm>
#include <cassert>
#include <vector>

/// Returns how many children get a cookie at least as large as they need.
std::size_t children_content(std::vector<int> needs, std::vector<int> cookies) {
    std::sort(needs.begin(), needs.end());
    std::sort(cookies.begin(), cookies.end());
    std::size_t content = 0;
    for (int cookie : cookies)  // each cookie goes to the least demanding child left
        if (content < needs.size() && cookie >= needs[content]) ++content;
    return content;
}

int main() {
    assert(children_content({1, 2, 3}, {1, 1}) == 1);
    assert(children_content({2, 1}, {3, 1, 2}) == 2 && children_content({5}, {}) == 0);
}
```

### C# (.NET)

```csharp
using static Algorithms;

Check(FewestJumps([2, 3, 1, 1, 4]) == 2 && FewestJumps([0]) == 0);
Check(FewestJumps([1, 0, 2]) == null);

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}

static class Algorithms
{
    // Returns the fewest jumps to the last place, or null if it cannot be reached.
    public static int? FewestJumps(int[] longestJumps)
    {
        int jumps = 0, reach = 0, farthest = 0; // reach: the limit with the jumps so far
        for (var place = 0; place < longestJumps.Length - 1; place++)
        {
            farthest = Math.Max(farthest, place + longestJumps[place]);
            if (place < reach) continue;
            if (farthest == place) return null;
            jumps++;
            reach = farthest;
        }
        return jumps;
    }
}
```

### Go

```go
package main

import "slices"

// childrenContent returns how many children get a cookie at least as large as they need.
func childrenContent(needs, cookies []int) int {
	needs, cookies = slices.Sorted(slices.Values(needs)), slices.Sorted(slices.Values(cookies))
	content := 0
	for _, cookie := range cookies { // each cookie goes to the least demanding child left
		if content < len(needs) && cookie >= needs[content] {
			content++
		}
	}
	return content
}

// check panics when a condition does not hold.
func check(condition bool) {
	if !condition {
		panic("check failed")
	}
}

func main() {
	check(childrenContent([]int{1, 2, 3}, []int{1, 1}) == 1)
	check(childrenContent([]int{2, 1}, []int{3, 1, 2}) == 2)
}
```

### Java

```java
public class Main {
    /** Returns the fewest jumps to the last place, or -1 if it cannot be reached. */
    static int fewestJumps(int[] longestJumps) {
        int jumps = 0;
        int reach = 0; // the limit with the jumps so far
        int farthest = 0;
        for (int place = 0; place < longestJumps.length - 1; place++) {
            farthest = Math.max(farthest, place + longestJumps[place]);
            if (place < reach) continue;
            if (farthest == place) return -1;
            jumps++;
            reach = farthest;
        }
        return jumps;
    }

    /** Throws when a condition does not hold. */
    static void check(boolean condition) {
        if (!condition) throw new AssertionError("check failed");
    }

    public static void main(String[] args) {
        check(fewestJumps(new int[] {2, 3, 1, 1, 4}) == 2 && fewestJumps(new int[] {0}) == 0);
        check(fewestJumps(new int[] {1, 0, 2}) == -1);
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';

/** Returns the fewest jumps to the last place, or null if it cannot be reached. */
function fewestJumps(longestJumps) {
  let jumps = 0;
  let reach = 0; // the limit with the jumps so far
  let farthest = 0;
  for (let place = 0; place < longestJumps.length - 1; place += 1) {
    farthest = Math.max(farthest, place + longestJumps[place]);
    if (place < reach) continue;
    if (farthest === place) return null;
    jumps += 1;
    reach = farthest;
  }
  return jumps;
}

assert.equal(fewestJumps([2, 3, 1, 1, 4]), 2);
assert.equal(fewestJumps([0]), 0);
assert.equal(fewestJumps([1, 0, 2]), null);
```

### Rust

```rust
/// Returns how many children get a cookie at least as large as they need.
fn children_content(mut needs: Vec<u32>, mut cookies: Vec<u32>) -> usize {
    needs.sort();
    cookies.sort();
    let mut content = 0;
    for cookie in cookies {
        // each cookie goes to the least demanding child left
        if needs.get(content).is_some_and(|&need| cookie >= need) {
            content += 1;
        }
    }
    content
}

fn main() {
    assert_eq!(children_content(vec![1, 2, 3], vec![1, 1]), 1);
    assert_eq!(children_content(vec![2, 1], vec![3, 1, 2]), 2);
}
```

## Variants

- **Sort and scan**: activity selection, fractional knapsack.
- **Heap based**: Huffman, Prim, Dijkstra, merging ropes.
- **Greedy with regret**: take a choice now, but keep it in a heap so that it can be swapped later. Used for scheduling jobs with deadlines.
- **Approximation**: greedy is sometimes not optimal but provably close. For set cover, it is within a factor of about ln(n).
- **Matroids**: the structure for which greedy always works. Spanning trees are the best known example.

## When to use / signals in a problem

An optimization problem where a sort order or priority queue suggests an obvious next choice. If you cannot prove the choice safe, suspect `dynamic-programming`.

## Pitfalls

- Trusting a rule because it works on the examples. Look for a counter-example with 3 or 4 items first.
- Sorting by the wrong key. Several keys often look reasonable.
- 0/1 knapsack and general coin systems: greedy fails on both.
- Wrong handling of ties.

## Notes

Greedy looks at one choice per step, and dynamic programming looks at all of them. If you cannot prove the choice safe, start with dynamic programming, and see whether the winning choice always follows a simple rule.
