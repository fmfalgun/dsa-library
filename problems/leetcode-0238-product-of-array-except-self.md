---
slug: leetcode-0238-product-of-array-except-self
kind: problem
title: "Product of Array Except Self"
summary: "For each position, the product of all other items, without using division."
source: leetcode
source_id: "238"
url: https://leetcode.com/problems/product-of-array-except-self/
difficulty: Medium
uses: [prefix-sums]
languages: [python]
tags: [arrays, prefix-sums]
status: unsolved
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Problem in my own words

Return an array in which each entry is the product of all numbers except the one at that position. Division is not allowed and the time must be O(n).

## Constraints

Up to about 10^5 numbers; all products fit in 32 bits. Check the judge page for the exact limits.

## Key observation

The product of all others is the product of everything to the left times the product of everything to the right. Both can be built up in one pass each.

## Approaches

### Brute force

Multiply all others for each position. O(n^2) time.

### Optimal: products from the left and from the right

Write the left products into the answer, then multiply by the right products while going back. O(n) time, O(1) space besides the answer.

## Solution

```python
def products_of_others(numbers: list[int]) -> list[int]:
    """Return, for each position, the product of all other numbers."""
    products = []
    left_product = 1
    for number in numbers:
        products.append(left_product)
        left_product *= number
    right_product = 1
    for position in range(len(numbers) - 1, -1, -1):
        products[position] *= right_product
        right_product *= numbers[position]
    return products


assert products_of_others([1, 2, 3, 4]) == [24, 12, 8, 6]
assert products_of_others([-1, 1, 0, -3, 3]) == [0, 0, 9, 0, 0]
assert products_of_others([0, 2, 0]) == [0, 0, 0]
```

## Edge cases and pitfalls

- Division would fail as soon as one number is 0.
- With one zero, only its own position is not 0. With two zeros, everything is 0.
- Use the running product before including the current item.

## What this problem teaches

`prefix-sums` work with other operations too, and a pass from each side replaces "everything except this one".
