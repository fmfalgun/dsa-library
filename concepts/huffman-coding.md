---
slug: huffman-coding
kind: concept
title: Huffman coding
summary: Builds the shortest prefix-free binary code for given symbol frequencies by repeatedly merging the two rarest.
type: algorithm
aliases: [huffman tree]
complexity:
  build: {time: "O(k log k)", space: "O(k)"}
  encode: {time: "O(n)", space: "O(n)"}
prerequisites: [greedy, heap, binary-tree]
related: [trie]
tags: [greedy, heaps, trees]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

Morse code gives the common letter E a single dot and the rare letter Q four signals. Short codes for common symbols and long ones for rare symbols make the whole message shorter. Huffman coding finds the best such code.

## How it works

**Prefix-free** means that no code is the beginning of another. Then a stream of bits can be decoded without separators. Such a code is a binary tree with the symbols at the leaves: left is 0 and right is 1.

1. Make a leaf for each symbol, weighted by its frequency.
2. Remove the two lightest nodes and join them under a new node with their total weight.
3. Put the new node back. Repeat until one node is left.

For a:45, b:13, c:12, d:16, e:9, f:5:

| Merge | New weight | Remaining weights |
| --- | --- | --- |
| f 5 + e 9 | 14 | 12, 13, 14, 16, 45 |
| c 12 + b 13 | 25 | 14, 16, 25, 45 |
| 14 + d 16 | 30 | 25, 30, 45 |
| 25 + 30 | 55 | 45, 55 |
| a 45 + 55 | 100 | done |

One result: a = 0, c = 100, b = 101, f = 1100, e = 1101, d = 111.

**Total length** = sum of frequency times code length = 45 * 1 + (12 + 13 + 16) * 3 + (5 + 9) * 4 = 224 bits. It also equals the sum of all merge weights: 14 + 25 + 30 + 55 + 100 = 224. A fixed 3-bit code would need 300.

**Why greedy is correct.** In some best tree, the two rarest symbols are siblings at the deepest level, because swapping a rare symbol with a deeper common one never makes the code longer. Merge them into one symbol, and the rest is a smaller problem of the same kind.

## Operations and complexity

With k different symbols and a text of length n:

| Step | Time |
| --- | --- |
| count frequencies | O(n) |
| build the tree with a heap | O(k log k) |
| build it when the frequencies are sorted, with two queues | O(k) |
| encode | O(n) plus the output size |
| decode | O(number of bits) |

The average code length L satisfies H <= L < H + 1, where H is the entropy of the symbol distribution.

## Implementation

```python
"""Huffman coding: build codes, encode and decode."""

import heapq
from collections import Counter
from itertools import count


def build_codes(frequencies):
    """Return {symbol: code} for a non-empty mapping of symbol to frequency."""
    order = count()  # breaks ties, so that trees are never compared with each other
    waiting = [(weight, next(order), symbol) for symbol, weight in frequencies.items()]
    heapq.heapify(waiting)
    if len(waiting) == 1:
        return {waiting[0][2]: "0"}
    while len(waiting) > 1:
        left_weight, _, left = heapq.heappop(waiting)
        right_weight, _, right = heapq.heappop(waiting)
        heapq.heappush(waiting, (left_weight + right_weight, next(order), (left, right)))

    codes, open_nodes = {}, [(waiting[0][2], "")]
    while open_nodes:
        node, code = open_nodes.pop()
        if isinstance(node, tuple):  # an inner node; symbols must not be tuples
            open_nodes += [(node[0], code + "0"), (node[1], code + "1")]
        else:
            codes[node] = code
    return codes


def encode(text, codes):
    """Return the bits of text as a string of 0 and 1."""
    return "".join(codes[symbol] for symbol in text)


def decode(bits, codes):
    """Return the text for a string of bits, reading one code after another."""
    symbols = {code: symbol for symbol, code in codes.items()}
    decoded, current = [], ""
    for bit in bits:
        current += bit
        if current in symbols:
            decoded.append(symbols[current])
            current = ""
    return "".join(decoded)


frequencies = {"a": 45, "b": 13, "c": 12, "d": 16, "e": 9, "f": 5}
codes = build_codes(frequencies)
assert codes == {"a": "0", "c": "100", "b": "101", "f": "1100", "e": "1101", "d": "111"}
assert sum(frequencies[symbol] * len(code) for symbol, code in codes.items()) == 224
message = "abracadabra"
message_codes = build_codes(Counter(message))
assert decode(encode(message, message_codes), message_codes) == message
assert len(encode(message, message_codes)) == 23
```

Real programs pack the bits into bytes and also store the code table or the tree.

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>

enum { MAX_SYMBOLS = 64 };

/* Returns the index of the smallest weight that is still in use (above 0). */
static int lightest(const long *weights, int count) {
    int best = -1;
    for (int index = 0; index < count; index++)
        if (weights[index] > 0 && (best < 0 || weights[index] < weights[best])) best = index;
    return best;
}

/* Fills lengths with the number of bits per symbol, for 2 to MAX_SYMBOLS symbols. O(n^2). */
void code_lengths(const int *frequencies, int count, int *lengths) {
    long weights[2 * MAX_SYMBOLS] = {0};
    int parent[2 * MAX_SYMBOLS] = {0}, root = 2 * count - 2;
    for (int index = 0; index < count; index++) weights[index] = frequencies[index];
    for (int node = count; node <= root; node++) { /* each round joins the two lightest trees */
        long joined = 0;
        for (int side = 0; side < 2; side++) {
            int child = lightest(weights, node);
            joined += weights[child];
            weights[child] = 0;
            parent[child] = node;
        }
        weights[node] = joined;
    }
    for (int symbol = 0; symbol < count; symbol++) {
        lengths[symbol] = 0;
        for (int node = symbol; node != root; node = parent[node]) lengths[symbol]++;
    }
}

int main(void) {
    int frequencies[] = {45, 13, 12, 16, 9, 5}, expected[] = {1, 3, 3, 3, 4, 4}, lengths[6], total = 0;
    code_lengths(frequencies, 6, lengths);
    for (int index = 0; index < 6; index++) {
        assert(lengths[index] == expected[index]);
        total += lengths[index] * frequencies[index];
    }
    assert(total == 224);
    return 0;
}
```

### C++

```cpp
#include <cassert>
#include <functional>
#include <queue>
#include <vector>

/// Returns the total number of bits of the best prefix code, for at least two symbols.
long long total_bits(const std::vector<long long>& frequencies) {
    std::priority_queue waiting(frequencies.begin(), frequencies.end(), std::greater<long long>());
    long long total = 0;
    while (waiting.size() > 1) {
        long long joined = waiting.top();
        waiting.pop();
        joined += waiting.top();
        waiting.pop();
        total += joined;  // every symbol below the new node gets one bit longer
        waiting.push(joined);
    }
    return total;
}

int main() {
    assert(total_bits({45, 13, 12, 16, 9, 5}) == 224);
    assert(total_bits({1, 1}) == 2);
}
```

### C# (.NET)

```csharp
using static Algorithms;

var frequencies = new Dictionary<char, int> { ['a'] = 45, ['b'] = 13, ['c'] = 12, ['d'] = 16, ['e'] = 9, ['f'] = 5 };
var codes = BuildCodes(frequencies);
Check(frequencies.Sum(pair => pair.Value * codes[pair.Key].Length) == 224);
Check(!codes.Values.Any(code => codes.Values.Any(other => other != code && other.StartsWith(code))));

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}

static class Algorithms
{
    // Returns the code of every symbol; a single symbol gets the code "0".
    public static Dictionary<char, string> BuildCodes(Dictionary<char, int> frequencies)
    {
        if (frequencies.Count == 1) return new() { [frequencies.Keys.Single()] = "0" };
        var codes = frequencies.Keys.ToDictionary(symbol => symbol, _ => "");
        var waiting = new PriorityQueue<string, int>(frequencies.Select(pair => (pair.Key.ToString(), pair.Value)));
        while (waiting.Count > 1)
        {
            waiting.TryDequeue(out var first, out var firstWeight);
            waiting.TryDequeue(out var second, out var secondWeight);
            foreach (var symbol in first!) codes[symbol] = "0" + codes[symbol];
            foreach (var symbol in second!) codes[symbol] = "1" + codes[symbol];
            waiting.Enqueue(first + second, firstWeight + secondWeight);
        }
        return codes;
    }
}
```

### Go

```go
package main

import (
	"cmp"
	"slices"
)

type tree struct {
	weight  int
	symbols string // all symbols below this node
}

// buildCodes returns the code of every symbol, for at least two symbols.
func buildCodes(frequencies map[rune]int) map[rune]string {
	var trees []tree
	codes := map[rune]string{}
	for symbol, count := range frequencies {
		trees = append(trees, tree{count, string(symbol)})
	}
	byWeight := func(first, second tree) int { return cmp.Compare(first.weight, second.weight) }
	for len(trees) > 1 {
		slices.SortFunc(trees, byWeight) // simple; a heap makes each round O(log n)
		for bit, joined := range trees[:2] {
			for _, symbol := range joined.symbols {
				codes[symbol] = string("01"[bit]) + codes[symbol]
			}
		}
		trees[1] = tree{trees[0].weight + trees[1].weight, trees[0].symbols + trees[1].symbols}
		trees = trees[1:]
	}
	return codes
}

// check panics when a condition does not hold.
func check(condition bool) {
	if !condition {
		panic("check failed")
	}
}

func main() {
	frequencies := map[rune]int{'a': 45, 'b': 13, 'c': 12, 'd': 16, 'e': 9, 'f': 5}
	total := 0
	for symbol, code := range buildCodes(frequencies) {
		total += len(code) * frequencies[symbol]
	}
	check(total == 224)
}
```

### Java

```java
import java.util.*;

public class Main {
    sealed interface Tree {
        int weight();
    }

    record Leaf(char symbol, int weight) implements Tree {}

    record Joined(Tree left, Tree right, int weight) implements Tree {}

    /** Returns the code of every symbol, for at least two symbols. */
    static Map<Character, String> buildCodes(Map<Character, Integer> frequencies) {
        PriorityQueue<Tree> waiting = new PriorityQueue<>(Comparator.comparingInt(Tree::weight));
        frequencies.forEach((symbol, count) -> waiting.add(new Leaf(symbol, count)));
        while (waiting.size() > 1) {
            Tree left = waiting.remove();
            Tree right = waiting.remove();
            waiting.add(new Joined(left, right, left.weight() + right.weight()));
        }
        Map<Character, String> codes = new HashMap<>();
        collect(waiting.remove(), "", codes);
        return codes;
    }

    /** Adds the codes of all symbols below tree; code is the way to it. */
    private static void collect(Tree tree, String code, Map<Character, String> codes) {
        switch (tree) {
            case Leaf leaf -> codes.put(leaf.symbol(), code);
            case Joined joined -> {
                collect(joined.left(), code + "0", codes);
                collect(joined.right(), code + "1", codes);
            }
        }
    }

    /** Throws when a condition does not hold. */
    static void check(boolean condition) {
        if (!condition) throw new AssertionError("check failed");
    }

    public static void main(String[] args) {
        Map<Character, Integer> frequencies = Map.of('a', 45, 'b', 13, 'c', 12, 'd', 16, 'e', 9, 'f', 5);
        Map<Character, String> codes = buildCodes(frequencies);
        int total = 0;
        for (char symbol : codes.keySet()) total += codes.get(symbol).length() * frequencies.get(symbol);
        check(total == 224 && codes.get('a').length() == 1);
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';

/** Returns the code of every symbol, for at least two symbols. */
function buildCodes(frequencies) {
  const codes = Object.fromEntries(Object.keys(frequencies).map((symbol) => [symbol, '']));
  let trees = Object.entries(frequencies).map(([symbol, weight]) => ({ weight, symbols: [symbol] }));
  while (trees.length > 1) {
    trees.sort((first, second) => first.weight - second.weight); // simple; a heap is faster
    const [left, right, ...others] = trees;
    for (const symbol of left.symbols) codes[symbol] = `0${codes[symbol]}`;
    for (const symbol of right.symbols) codes[symbol] = `1${codes[symbol]}`;
    trees = [...others, { weight: left.weight + right.weight, symbols: [...left.symbols, ...right.symbols] }];
  }
  return codes;
}

/** Returns the text behind a string of bits. */
function decode(bits, codes) {
  const symbolOf = new Map(Object.entries(codes).map(([symbol, code]) => [code, symbol]));
  let [text, read] = ['', ''];
  for (const bit of bits) {
    read += bit;
    if (!symbolOf.has(read)) continue;
    text += symbolOf.get(read); // no code starts another one, so this is final
    read = '';
  }
  return text;
}

const codes = buildCodes({ a: 45, b: 13, c: 12, d: 16, e: 9, f: 5 });
const bits = [...'faced'].map((symbol) => codes[symbol]).join('');
assert.equal(decode(bits, codes), 'faced');
assert.equal(codes.a.length, 1);
```

### Rust

```rust
use std::cmp::Reverse;
use std::collections::HashMap;

enum Tree {
    Leaf(char),
    Joined(Box<Tree>, Box<Tree>),
}

/// Adds the codes of all symbols below tree; code is the way to it.
fn collect(tree: &Tree, code: String, codes: &mut HashMap<char, String>) {
    match tree {
        Tree::Leaf(symbol) => {
            codes.insert(*symbol, code);
        }
        Tree::Joined(left, right) => {
            collect(left, format!("{code}0"), codes);
            collect(right, format!("{code}1"), codes);
        }
    }
}

/// Returns the code of every symbol, for at least two symbols.
fn build_codes(frequencies: &[(char, u32)]) -> HashMap<char, String> {
    let mut trees: Vec<(u32, Tree)> =
        frequencies.iter().map(|&(symbol, count)| (count, Tree::Leaf(symbol))).collect();
    let mut codes = HashMap::new();
    while trees.len() > 1 {
        trees.sort_by_key(|(weight, _)| Reverse(*weight)); // simple; a heap is faster
        if let (Some(left), Some(right)) = (trees.pop(), trees.pop()) {
            trees.push((left.0 + right.0, Tree::Joined(Box::new(left.1), Box::new(right.1))));
        }
    }
    if let Some((_, root)) = trees.pop() {
        collect(&root, String::new(), &mut codes);
    }
    codes
}

fn main() {
    let frequencies = [('a', 45), ('b', 13), ('c', 12), ('d', 16), ('e', 9), ('f', 5)];
    let codes = build_codes(&frequencies);
    let total: usize = frequencies.iter().map(|&(symbol, count)| count as usize * codes[&symbol].len()).sum();
    assert_eq!(total, 224);
}
```

## Variants

- **Canonical Huffman**: only the code lengths are stored, and codes are assigned in a fixed order. Used by DEFLATE (ZIP, PNG).
- **k-ary**: joins k nodes at a time. Add symbols with frequency 0 until (symbols - 1) is divisible by (k - 1).
- **Adaptive**: updates the tree while reading, so no first pass is needed.
- **Arithmetic coding**: can use fractions of a bit per symbol and gets closer to the entropy.

## When to use / signals in a problem

- Lossless compression with known frequencies.
- "Merge piles, where each merge costs the sum": the same algorithm, if any two piles can be merged.
- If only neighbours can be merged, use interval DP instead.

## Pitfalls

- A single symbol gives a tree without edges. Handle it separately, or its code is empty.
- Ties can give different trees. All have the same total length, but encoder and decoder must use the same one.
- Heap entries with equal weight compare the next field. Add a counter.
- Compressing small files: the stored table can be larger than the saving.

## Notes

For exams: a tree for k symbols has k - 1 inner nodes. The longest possible code has k - 1 bits, which happens with frequencies like the Fibonacci numbers. If the largest frequency is less than the sum of the two smallest and k is a power of two, all codes have equal length.
