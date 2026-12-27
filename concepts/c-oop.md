---
slug: c-oop
kind: concept
title: "Object-oriented style in C"
summary: "Encapsulation, polymorphism and inheritance built by hand with structs and function pointers."
type: language
aliases: []
prerequisites: [c-features]
related: []
tags: [c, oop]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Overview

C has no classes, but large C programs, such as the Linux kernel, still use object-oriented design. Building the parts by hand also shows what C++ does for you behind the scenes.

| Idea | In C |
| --- | --- |
| Object | a struct |
| Method | a function whose first parameter is a pointer to the struct |
| Private data | the struct is declared in the header but defined only in the `.c` file |
| Constructor and destructor | functions such as `stack_create` and `stack_destroy` |
| Virtual method | a function pointer in a table |
| Inheritance | the parent struct is the first member |

## Syntax at a glance

| Task | C |
| --- | --- |
| Opaque type in the header | `typedef struct Stack Stack;` |
| Method | `bool stack_push(Stack *stack, int value);` |
| Table of methods | `struct ShapeMethods { double (*area)(const Shape *); };` |
| Call through the table | `shape->methods->area(shape)` |
| From parent to child | `(const Circle *)shape` when the parent is the first member |

## Examples

### Encapsulation with an opaque type

In a real project, the first part would be `stack.h` and the second part `stack.c`. Users of the header cannot reach the members, because they never see them.

```c
#include <assert.h>
#include <stdbool.h>
#include <stdlib.h>

/* ---- stack.h: what users see ---- */
typedef struct Stack Stack;
Stack *stack_create(size_t capacity);
void stack_destroy(Stack *stack);
bool stack_push(Stack *stack, int value);
bool stack_pop(Stack *stack, int *value);

/* ---- stack.c: hidden details ---- */
struct Stack {
    size_t count, capacity;
    int items[]; /* flexible array member: its size is chosen by malloc */
};

/* Returns an empty stack, or NULL when out of memory. */
Stack *stack_create(size_t capacity) {
    Stack *stack = malloc(sizeof *stack + capacity * sizeof stack->items[0]);
    if (stack != NULL) *stack = (Stack){.count = 0, .capacity = capacity};
    return stack;
}

/* Releases the stack; NULL is allowed. */
void stack_destroy(Stack *stack) { free(stack); }

/* Adds value; returns false if the stack is full. */
bool stack_push(Stack *stack, int value) {
    if (stack->count == stack->capacity) return false;
    stack->items[stack->count++] = value;
    return true;
}

/* Removes the top item into *value; returns false if the stack is empty. */
bool stack_pop(Stack *stack, int *value) {
    if (stack->count == 0) return false;
    *value = stack->items[--stack->count];
    return true;
}

int main(void) {
    Stack *stack = stack_create(2);
    int value = 0;
    assert(stack != NULL && stack_push(stack, 1) && stack_push(stack, 2) && !stack_push(stack, 3));
    assert(stack_pop(stack, &value) && value == 2);
    stack_destroy(stack);
    return 0;
}
```

### Inheritance and polymorphism with a method table

Each object points to the table of its type. This is how most C++ compilers implement virtual methods, where the table is called the vtable.

```c
#include <assert.h>

typedef struct Shape Shape;

typedef struct {
    double (*area)(const Shape *shape);
    const char *name;
} ShapeMethods;

struct Shape {
    const ShapeMethods *methods; /* every object knows the methods of its type */
};

typedef struct {
    Shape base; /* first member, so a Circle pointer is also a valid Shape pointer */
    double radius;
} Circle;

typedef struct {
    Shape base;
    double width, height;
} Rectangle;

/* Returns the area of a circle. */
static double circle_area(const Shape *shape) {
    const Circle *circle = (const Circle *)shape;
    return 3.0 * circle->radius * circle->radius; /* a rough pi keeps the numbers exact */
}

/* Returns the area of a rectangle. */
static double rectangle_area(const Shape *shape) {
    const Rectangle *rectangle = (const Rectangle *)shape;
    return rectangle->width * rectangle->height;
}

static const ShapeMethods CIRCLE_METHODS = {circle_area, "circle"};
static const ShapeMethods RECTANGLE_METHODS = {rectangle_area, "rectangle"};

/* Works for every shape, including types that are written later. */
static double total_area(const Shape *const *shapes, int count) {
    double total = 0;
    for (int index = 0; index < count; index++) total += shapes[index]->methods->area(shapes[index]);
    return total;
}

int main(void) {
    Circle circle = {{&CIRCLE_METHODS}, 2};
    Rectangle rectangle = {{&RECTANGLE_METHODS}, 3, 4};
    const Shape *shapes[] = {&circle.base, &rectangle.base};
    assert(total_area(shapes, 2) == 24.0);
    assert(shapes[1]->methods->name[0] == 'r');
    return 0;
}
```

## Pitfalls

- The cast from parent to child is not checked. Casting to the wrong type is undefined behaviour.
- The parent must be the first member, or the addresses do not match.
- Nobody calls a destructor for you. Every way out of a function must release what it created.
- Do not build this machinery for a single type; plain functions are simpler.

## Notes

- Prefix all functions of a type with its name, such as `stack_push`, because C has no namespaces.
- `FILE *` with `fopen`, `fread` and `fclose` is an opaque type from the standard library.
- A flexible array member saves a second `malloc`, but the struct must then live on the heap.
