---
slug: go-basics
kind: concept
title: "Go basics"
summary: "Types, conditions, the single loop keyword, functions, slices, maps, strings and errors in Go."
type: language
aliases: []
prerequisites: []
related: []
tags: [go, language-basics]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Overview

Go is a small, compiled language with garbage collection. Run a file with `go run main.go`, and format it with `gofmt`. There is only one accepted layout.

- A program is `package main` with a function `main`.
- `:=` declares a variable and finds its type. An unused variable or import is a compile error.
- Every variable starts with a useful **zero value**: `0`, `""`, `false` or `nil`.
- There are no exceptions. A function that can fail returns an `error` as its last result.

## Syntax at a glance

| Task | Go |
| --- | --- |
| Declare | `count := 5` or `var count int` |
| Constant | `const limit = 10` |
| Print | `fmt.Println("x =", x)` or `fmt.Printf("%d %v\n", x, y)` |
| Condition (no brackets) | `if x > 0 { ... } else { ... }` |
| Condition with a statement | `if n, err := f(); err == nil { ... }` |
| Counting loop | `for i := range 5` or `for i := 0; i < 5; i++` |
| While loop | `for x < 100 { ... }` |
| Endless loop | `for { ... }` |
| Loop over items | `for index, item := range items` |
| Slice | `values := []int{1, 2, 3}` |
| Add at the end | `values = append(values, 4)` |
| Map | `counts := map[string]int{"a": 1}` |
| Look up in a map | `value, found := counts["a"]` |
| Ignore a result | `_, err := f()` |
| Text to number | `strconv.Atoi(text)` |

A name that starts with a **capital letter** is visible in other packages. All other names are private to the package.

## Examples

### Conditions, loops and functions

```go
package main

// describe returns a word for the sign of number.
func describe(number int) string {
	switch { // cases do not run on into the next one
	case number > 0:
		return "positive"
	case number == 0:
		return "zero"
	default:
		return "negative"
	}
}

// limits returns two results.
func limits(values []int) (low, high int) {
	low, high = values[0], values[0]
	for _, value := range values {
		low, high = min(low, value), max(high, value)
	}
	return low, high
}

// sum accepts any number of values.
func sum(values ...int) int {
	total := 0
	for _, value := range values {
		total += value
	}
	return total
}

// check panics when a condition does not hold.
func check(condition bool) {
	if !condition {
		panic("check failed")
	}
}

func main() {
	check(describe(5) == "positive" && describe(-5) == "negative")
	low, high := limits([]int{4, 1, 9})
	check(low == 1 && high == 9)
	check(sum(1, 2, 3) == 6 && sum([]int{4, 5}...) == 9)
	check(7/2 == 3 && 7/2.0 == 3.5)
}
```

### Slices, maps and strings

A slice is a small value with a pointer, a length and a capacity. Copying the slice does not copy the items.

```go
package main

import (
	"slices"
	"strings"
)

// countWords counts how often each word occurs.
func countWords(text string) map[string]int {
	counts := map[string]int{}
	for _, word := range strings.Fields(text) {
		counts[word]++ // a missing key counts as 0
	}
	return counts
}

// check panics when a condition does not hold.
func check(condition bool) {
	if !condition {
		panic("check failed")
	}
}

func main() {
	counts := countWords("to be or not to be")
	_, found := counts["maybe"]
	check(counts["to"] == 2 && !found && len(counts) == 4)

	values := []int{3, 1, 2}
	shared := values
	shared[0] = 9 // both names see the same items
	check(values[0] == 9)
	independent := slices.Clone(values)
	independent[0] = 0
	check(values[0] == 9)
	slices.Sort(values)
	check(slices.Equal(values, []int{1, 2, 9}) && len(values[1:]) == 2)

	word := "né"
	check(len(word) == 3 && len([]rune(word)) == 2) // len counts bytes, a rune is a character
	check(strings.ToUpper("go")+"!" == "GO!")
}
```

### Errors

```go
package main

import (
	"errors"
	"fmt"
	"strconv"
)

var errUnlikely = errors.New("unlikely age")

// parseAge returns the age in text, or an error that explains the problem.
func parseAge(text string) (int, error) {
	age, err := strconv.Atoi(text)
	if err != nil {
		return 0, fmt.Errorf("parse age: %w", err) // %w keeps the original error inside
	}
	if age < 0 || age > 150 {
		return 0, fmt.Errorf("%w: %d", errUnlikely, age)
	}
	return age, nil
}

// check panics when a condition does not hold.
func check(condition bool) {
	if !condition {
		panic("check failed")
	}
}

func main() {
	age, err := parseAge("42")
	check(age == 42 && err == nil)
	_, err = parseAge("900")
	check(errors.Is(err, errUnlikely) && err.Error() == "unlikely age: 900")
	_, err = parseAge("abc")
	check(errors.Is(err, strconv.ErrSyntax))
}
```

## Pitfalls

- `:=` inside an inner block creates a new variable that hides the outer one. Use `=` to change the outer one.
- Writing to a map that is `nil` panics. Create it with `map[string]int{}` or `make`.
- `append` may or may not reuse the old memory. Always use its result, and `slices.Clone` before sharing.
- The order of a map in a loop is random.
- Numbers of different types do not mix: write `float64(count) * 0.5`.
- An ignored `err` hides the real cause of later trouble.

## Notes

- There is no `while`, no `? :` operator and no function overloading.
- `defer file.Close()` runs at the end of the function, whichever way it ends.
- `go vet` and `go test` come with the language.
