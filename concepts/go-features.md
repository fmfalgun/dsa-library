---
slug: go-features
kind: concept
title: "Go language features"
summary: "Goroutines, channels, select, defer, closures, generics and custom iterators in Go."
type: language
aliases: []
prerequisites: [go-basics]
related: []
tags: [go]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Overview

Go's best-known feature is **concurrency**. A **goroutine** is a function that runs at the same time as others and costs only a few kilobytes. **Channels** pass values between goroutines. The advice of the Go authors: do not communicate by sharing memory; share memory by communicating.

## Syntax at a glance

| Feature | Example |
| --- | --- |
| Start a goroutine | `go work()` |
| Create a channel | `results := make(chan int)` |
| Channel with a buffer | `make(chan int, 10)` |
| Send and receive | `results <- 5` and `value := <-results` |
| No more values | `close(results)` |
| Receive until closed | `for value := range results` |
| Wait for the first event | `select { case v := <-a: ... case <-done: ... }` |
| Wait for several goroutines | `sync.WaitGroup` |
| Protect shared data | `sync.Mutex` with `Lock` and `Unlock` |
| Run at the end of the function | `defer cleanUp()` |
| Generic function | `func largest[T cmp.Ordered](items []T) T` |
| Function as a value | `func(x int) int { return x * 2 }` |

## Examples

### Goroutines and channels

```go
package main

import (
	"sync"
	"time"
)

// square reads numbers until the channel is closed and sends their squares.
func square(numbers <-chan int, squares chan<- int) {
	for number := range numbers {
		squares <- number * number
	}
}

// sumOfSquares spreads the work over several goroutines.
func sumOfSquares(limit, workers int) int {
	numbers, squares := make(chan int), make(chan int)
	var working sync.WaitGroup
	for range workers {
		working.Add(1)
		go func() {
			defer working.Done()
			square(numbers, squares)
		}()
	}
	go func() {
		for number := 1; number <= limit; number++ {
			numbers <- number
		}
		close(numbers) // tells the workers that nothing follows
		working.Wait()
		close(squares)
	}()
	total := 0
	for result := range squares {
		total += result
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
	check(sumOfSquares(100, 4) == 338350)

	never := make(chan int)
	select { // waits for whichever comes first
	case <-never:
		panic("nobody sends here")
	case <-time.After(time.Millisecond):
	}
}
```

### Mutex, defer and recover

```go
package main

import (
	"fmt"
	"sync"
)

// counter can be used by many goroutines at once.
type counter struct {
	mutex sync.Mutex
	count int
}

// add increases the count by one; defer unlocks whatever happens.
func (c *counter) add() {
	c.mutex.Lock()
	defer c.mutex.Unlock()
	c.count++
}

// divide turns a panic into an ordinary error.
func divide(first, second int) (result int, err error) {
	defer func() {
		if problem := recover(); problem != nil {
			err = fmt.Errorf("recovered: %v", problem)
		}
	}()
	return first / second, nil
}

// check panics when a condition does not hold.
func check(condition bool) {
	if !condition {
		panic("check failed")
	}
}

func main() {
	var total counter
	var working sync.WaitGroup
	for range 1000 {
		working.Add(1)
		go func() {
			defer working.Done()
			total.add()
		}()
	}
	working.Wait()
	check(total.count == 1000)

	result, err := divide(6, 3)
	check(result == 2 && err == nil)
	_, err = divide(1, 0)
	check(err != nil)
}
```

### Generics, closures and iterators

```go
package main

import (
	"cmp"
	"iter"
	"slices"
)

// largest works for every type that can be ordered.
func largest[T cmp.Ordered](items []T) T {
	best := items[0]
	for _, item := range items {
		best = max(best, item)
	}
	return best
}

// transform applies a function to every item.
func transform[From, To any](items []From, change func(From) To) []To {
	changed := make([]To, 0, len(items))
	for _, item := range items {
		changed = append(changed, change(item))
	}
	return changed
}

// makeCounter returns a function that remembers how often it was called.
func makeCounter() func() int {
	count := 0
	return func() int {
		count++
		return count
	}
}

// fibonacci returns an endless sequence for use with range.
func fibonacci() iter.Seq[int] {
	return func(yield func(int) bool) {
		current, following := 0, 1
		for yield(current) { // false when the loop is left
			current, following = following, current+following
		}
	}
}

// check panics when a condition does not hold.
func check(condition bool) {
	if !condition {
		panic("check failed")
	}
}

func main() {
	check(largest([]int{3, 9, 4}) == 9 && largest([]string{"heap", "tree"}) == "tree")
	lengths := transform([]string{"a", "bcd"}, func(word string) int { return len(word) })
	check(slices.Equal(lengths, []int{1, 3}))
	next := makeCounter()
	next()
	check(next() == 2)

	var small []int
	for number := range fibonacci() {
		if number > 20 {
			break
		}
		small = append(small, number)
	}
	check(slices.Equal(small, []int{0, 1, 1, 2, 3, 5, 8, 13}))
}
```

## Pitfalls

- Sending on a channel without a buffer waits until somebody receives. If nobody does, the goroutine waits forever.
- Only the sender should close a channel. Sending on a closed channel panics.
- When `main` returns, all goroutines are stopped, finished or not.
- Two goroutines that use the same variable, at least one of them writing, need a mutex or a channel. Find mistakes with `go run -race`.
- `defer` runs at the end of the function, not of the loop round.

## Notes

- Pass a `context.Context` to cancel work and to set time limits, above all for network calls.
- Use `panic` only for programming mistakes, and `error` for everything that can be expected to go wrong.
