---
slug: c-features
kind: concept
title: "C language features"
summary: "Structs, unions, enums, function pointers, the preprocessor, bit fields of memory, and the procedural style of C."
type: language
aliases: []
prerequisites: [c-basics]
related: []
tags: [c]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Overview

A C program is a set of functions that work on data. There are no classes, exceptions or generics. The features on this page fill those gaps: structs group data, function pointers pass behaviour, and the preprocessor edits the source text before it is compiled.

The steps from source to program are: **preprocess** (`#include`, `#define`), **compile** each `.c` file to an object file, and **link** the object files and libraries.

## Syntax at a glance

| Feature | Example |
| --- | --- |
| Struct type | `typedef struct { int x, y; } Point;` |
| Access | `point.x`, or `pointer->x` through a pointer |
| Named start values | `Point p = {.y = 2};` (x becomes 0) |
| Unnamed value | `(Point){1, 2}` |
| Named numbers | `enum { RED, GREEN };` |
| Shared memory | `union { int number; float ratio; }` |
| Function pointer | `int (*operation)(int, int)` |
| Macro | `#define MAX_SIZE 100` |
| Private to a file | `static` before a function or global |
| Variable from another file | `extern int counter;` |
| Compile-time check | `_Static_assert(sizeof(int) >= 4, "int is too small");` |

## Examples

### Structs, enums and tagged unions

A union stores one of several types in the same memory. An enum next to it records which one is valid.

```c
#include <assert.h>

typedef enum { NUMBER, FRACTION } Kind;

typedef struct {
    Kind kind; /* tells which member of the union is valid */
    union {
        int number;
        struct { int top, bottom; } fraction;
    };
} Value;

/* Returns the value as a double. */
static double to_double(Value value) {
    switch (value.kind) {
        case NUMBER: return value.number;
        case FRACTION: return (double)value.fraction.top / value.fraction.bottom;
    }
    return 0;
}

int main(void) {
    Value whole = {.kind = NUMBER, .number = 3};
    Value half = {.kind = FRACTION, .fraction = {1, 2}};
    assert(to_double(whole) == 3.0 && to_double(half) == 0.5);
    Value copy = half; /* assignment copies the whole struct */
    copy.fraction.top = 3;
    assert(half.fraction.top == 1 && to_double(copy) == 1.5);
    return 0;
}
```

### Function pointers: passing behaviour

The library function `qsort` sorts any type because the caller supplies the comparison.

```c
#include <assert.h>
#include <stddef.h>
#include <stdlib.h>
#include <string.h>

/* Orders two strings by length for qsort, which passes pointers to the items. */
static int by_length(const void *first, const void *second) {
    size_t left = strlen(*(const char *const *)first), right = strlen(*(const char *const *)second);
    return (left > right) - (left < right);
}

static int add(int first, int second) { return first + second; }
static int multiply(int first, int second) { return first * second; }

/* Combines all values with operation, beginning with start. */
static int fold(const int *values, size_t count, int start, int (*operation)(int, int)) {
    for (size_t index = 0; index < count; index++) start = operation(start, values[index]);
    return start;
}

int main(void) {
    const char *words[] = {"queue", "heap", "tree-map", "set"};
    qsort(words, 4, sizeof words[0], by_length);
    assert(strcmp(words[0], "set") == 0 && strcmp(words[3], "tree-map") == 0);

    int values[] = {2, 3, 4};
    assert(fold(values, 3, 0, add) == 9 && fold(values, 3, 1, multiply) == 24);
    return 0;
}
```

### The preprocessor and static variables

```c
#include <assert.h>
#include <stdio.h>
#include <string.h>

#define ARRAY_LENGTH(array) (sizeof(array) / sizeof((array)[0]))
#define SQUARE(x) ((x) * (x)) /* without the brackets, SQUARE(1 + 2) would be 1 + 2 * 1 + 2 */

#ifdef VERBOSE
#define LOG(text) puts(text)
#else
#define LOG(text) ((void)0) /* disappears unless compiled with -DVERBOSE */
#endif

/* Returns 1, 2, 3 and so on; the variable keeps its value between calls. */
static int next_number(void) {
    static int number = 0;
    return ++number;
}

int main(void) {
    int values[7] = {0};
    LOG("starting");
    assert(ARRAY_LENGTH(values) == 7 && SQUARE(1 + 2) == 9);
    next_number();
    assert(next_number() == 2);

    char line[32];
    int length = snprintf(line, sizeof line, "%05.1f|%-4d|%x", 3.14159, 42, 255);
    assert(length == 13 && strcmp(line, "003.1|42  |ff") == 0);
    return 0;
}
```

## Pitfalls

- A macro repeats its argument: `SQUARE(i++)` changes `i` twice. Prefer a small function.
- Structs may contain unused padding bytes, so compare them member by member and not with `memcmp`.
- Reading a union member other than the one last written reinterprets the bytes.
- `static` means two things: on a global or function it hides the name from other files, and inside a function it keeps the value between calls.
- `const int *p` protects the value, while `int *const p` protects the pointer.

## Notes

- Read declarations from the name outwards: `int (*f)(int)` is a pointer to a function, while `int *f(int)` is a function returning a pointer.
- The usual error style is a return code, with `errno` for details in the standard library. Check every call that can fail.
- Order struct members from large to small to reduce padding.
