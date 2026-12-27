---
slug: c-basics
kind: concept
title: "C basics"
summary: "Types, conditions, loops, functions, arrays, strings, pointers and memory in C."
type: language
aliases: []
prerequisites: []
related: []
tags: [c, language-basics]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Overview

C is a small, compiled language close to the machine. Compile and run with `gcc -std=c17 -Wall -Wextra file.c -o app && ./app`. Always keep the warnings on.

- Every variable has a fixed type and must be declared before use.
- A program starts in `main`, and its return value 0 means success.
- Nothing is checked for you: reading outside an array or using freed memory is **undefined behaviour**, so anything can happen.

## Syntax at a glance

| Task | C |
| --- | --- |
| Whole number | `int count = 5;` |
| Exact size | `int32_t`, `uint64_t` from `<stdint.h>` |
| Object size or index | `size_t` |
| Fraction | `double ratio = 0.5;` |
| True or false | `bool` from `<stdbool.h>` |
| Constant | `const int limit = 10;` |
| Condition | `if (x > 0) { ... } else { ... }` |
| Counting loop | `for (int i = 0; i < n; i++)` |
| Choice by value | `switch (code) { case 1: ...; break; default: ...; }` |
| Array | `int values[5] = {1, 2, 3};` (the rest is 0) |
| Address and value | `&x` and `*pointer` |
| Text | `char name[] = "Asha";` ends with a zero byte |
| Print | `printf("%d %s\n", count, name);` |
| Reserve memory | `malloc(n * sizeof *pointer)` and later `free(pointer)` |

| printf code | Type |
| --- | --- |
| `%d` | `int` |
| `%ld` and `%lld` | `long` and `long long` |
| `%zu` | `size_t` |
| `%f` | `double` |
| `%c` and `%s` | one character and text |
| `%p` | pointer (cast it to `void *`) |

## Examples

### Conditions, loops and functions

```c
#include <assert.h>

/* Returns the number of days of a month (1..12) in a normal year, or 0 if invalid. */
static int days_in_month(int month) {
    switch (month) {
        case 2:
            return 28;
        case 4: case 6: case 9: case 11:
            return 30;
        default:
            return month >= 1 && month <= 12 ? 31 : 0;
    }
}

/* Returns the sum of the digits of a non-negative number. */
static int digit_sum(int number) {
    int sum = 0;
    while (number > 0) {
        sum += number % 10;
        number /= 10; /* whole-number division cuts off the fraction */
    }
    return sum;
}

int main(void) {
    assert(days_in_month(2) == 28 && days_in_month(12) == 31 && days_in_month(13) == 0);
    assert(digit_sum(1234) == 10);
    assert(7 / 2 == 3 && -7 / 2 == -3 && 7 / 2.0 == 3.5);
    return 0;
}
```

### Pointers, arrays and strings

A function receives copies of its arguments. To let it change a variable, pass the address. An array argument is really a pointer to its first item, so pass the length too.

```c
#include <assert.h>
#include <stddef.h>
#include <string.h>

/* Exchanges two variables of the caller. */
static void swap(int *first, int *second) {
    int saved = *first;
    *first = *second;
    *second = saved;
}

/* Returns the largest of count values (at least one). */
static int largest(const int *values, size_t count) {
    int best = values[0];
    for (size_t index = 1; index < count; index++)
        if (values[index] > best) best = values[index];
    return best;
}

int main(void) {
    int a = 1, b = 2;
    swap(&a, &b);
    assert(a == 2 && b == 1);

    int values[] = {4, 9, 7};
    size_t count = sizeof values / sizeof values[0]; /* works only where the array is declared */
    assert(count == 3 && largest(values, count) == 9);
    assert(*(values + 1) == values[1]); /* two ways to write the same thing */

    char name[10] = "Asha";
    assert(strlen(name) == 4 && sizeof name == 10 && name[4] == '\0');
    strcat(name, "!"); /* the array has room for it */
    assert(strcmp(name, "Asha!") == 0); /* == would compare addresses */
    return 0;
}
```

### Memory that you manage yourself

```c
#include <assert.h>
#include <stdlib.h>
#include <string.h>

/* Returns a new copy of text joined to itself, or NULL. The caller must free it. */
static char *twice(const char *text) {
    size_t length = strlen(text);
    char *joined = malloc(2 * length + 1); /* one more byte for the ending zero */
    if (joined == NULL) return NULL;
    memcpy(joined, text, length);
    memcpy(joined + length, text, length + 1);
    return joined;
}

int main(void) {
    char *text = twice("ab");
    assert(text != NULL && strcmp(text, "abab") == 0);
    free(text);
    return 0;
}
```

| Memory | Lifetime | Example |
| --- | --- | --- |
| Stack | until the function returns | `int x;` inside a function |
| Heap | until you call `free` | `malloc(...)` |
| Static | the whole run | globals and `static` variables |

## Pitfalls

- `if (x = 5)` assigns and is always true. The comparison is `==`.
- A missing `break` lets a `switch` run on into the next case.
- Never return the address of a local variable; it is gone after the return.
- Local variables start with random content. Give them a value.
- `gets` cannot limit its input and was removed from C. Use `fgets`.
- Signed overflow is undefined behaviour; unsigned numbers wrap around.
- Comparing `int` with `size_t` turns a negative number into a huge one.

## Notes

- Find memory errors early with `gcc -g -fsanitize=address,undefined`.
- Every `malloc` needs exactly one `free`: none is a leak, two are undefined behaviour.
- Declarations shared by several files go into a header (`.h`) with an include guard, and the code goes into the `.c` file.
