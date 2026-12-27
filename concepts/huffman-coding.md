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
