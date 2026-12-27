---
slug: go-oop
kind: concept
title: "Object-oriented style in Go"
summary: "Structs, methods, interfaces, embedding and composition: how Go does without classes and inheritance."
type: language
aliases: []
prerequisites: [go-basics]
related: []
tags: [go, oop]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Overview

Go has no classes and no inheritance. It uses three simpler parts:

- **Structs** hold data, and **methods** can be attached to them.
- **Interfaces** list methods. A type satisfies an interface automatically when it has these methods; nothing has to be declared.
- **Embedding** puts one struct into another and makes its methods available directly.

| Idea | In Go |
| --- | --- |
| Class | struct with methods |
| Constructor | a normal function, by habit named `NewAccount` |
| Private | the name starts with a small letter (private to the package) |
| Inheritance | embedding, which is composition |
| Polymorphism | interfaces |

## Syntax at a glance

| Task | Go |
| --- | --- |
| Struct | `type Point struct{ X, Y int }` |
| Create | `Point{X: 1, Y: 2}`, or `&Point{1, 2}` for a pointer |
| Method that reads | `func (p Point) Length() float64` |
| Method that changes | `func (p *Point) Move(dx int)` |
| Interface | `type Shape interface{ Area() float64 }` |
| Embedding | `type Dog struct{ Animal }` |
| Type test | `square, ok := shape.(Square)` |
| Choose by type | `switch s := shape.(type) { case Square: ... }` |
| Any type | `any` |

## Examples

### Structs, methods and encapsulation

```go
package main

import "errors"

var errNotEnough = errors.New("not enough money")

// Account is a bank account whose balance can never become negative.
type Account struct {
	Owner   string
	balance int // small letter: hidden from other packages
}

// NewAccount plays the part of a constructor.
func NewAccount(owner string, balance int) (*Account, error) {
	if balance < 0 {
		return nil, errors.New("negative balance")
	}
	return &Account{Owner: owner, balance: balance}, nil
}

// Withdraw needs a pointer receiver, because it changes the account.
func (a *Account) Withdraw(amount int) error {
	if amount > a.balance {
		return errNotEnough
	}
	a.balance -= amount
	return nil
}

// Balance returns the current balance.
func (a *Account) Balance() int { return a.balance }

// check panics when a condition does not hold.
func check(condition bool) {
	if !condition {
		panic("check failed")
	}
}

func main() {
	account, err := NewAccount("Asha", 500)
	check(err == nil && account.Withdraw(200) == nil && account.Balance() == 300)
	check(errors.Is(account.Withdraw(1000), errNotEnough) && account.Balance() == 300)
}
```

### Interfaces and polymorphism

```go
package main

import "fmt"

// Shape is satisfied by every type with an Area method.
type Shape interface{ Area() float64 }

// Square and Rectangle never mention Shape.
type Square struct{ Side float64 }

// Rectangle has two different sides.
type Rectangle struct{ Width, Height float64 }

// Area returns the area of the square.
func (s Square) Area() float64 { return s.Side * s.Side }

// Area returns the area of the rectangle.
func (r Rectangle) Area() float64 { return r.Width * r.Height }

// String makes fmt print a square in this form (the interface fmt.Stringer).
func (s Square) String() string { return fmt.Sprintf("Square(%g)", s.Side) }

// totalArea works for all shapes, including types that are written later.
func totalArea(shapes ...Shape) float64 {
	total := 0.0
	for _, shape := range shapes {
		total += shape.Area()
	}
	return total
}

// describe chooses by the real type inside the interface.
func describe(shape Shape) string {
	switch s := shape.(type) {
	case Square:
		return "all sides are " + fmt.Sprint(s.Side)
	case Rectangle:
		return "a rectangle"
	default:
		return "unknown"
	}
}

// check panics when a condition does not hold.
func check(condition bool) {
	if !condition {
		panic("check failed")
	}
}

func main() {
	check(totalArea(Square{3}, Rectangle{2, 5}) == 19)
	check(describe(Square{3}) == "all sides are 3" && describe(Rectangle{2, 5}) == "a rectangle")
	check(fmt.Sprint(Square{3}) == "Square(3)")
	check(Square{3} == Square{3}) // structs compare member by member
}
```

### Embedding instead of inheritance

```go
package main

// Animal holds what all animals share.
type Animal struct{ Name string }

// Introduce belongs to Animal and is also usable through types that embed it.
func (a Animal) Introduce() string { return "I am " + a.Name }

// Sound is replaced by Dog.
func (a Animal) Sound() string { return "..." }

// Dog has an Animal inside; it is not a kind of Animal.
type Dog struct {
	Animal
	Tricks []string
}

// Sound hides the version of the embedded Animal.
func (d Dog) Sound() string { return "woof" }

// check panics when a condition does not hold.
func check(condition bool) {
	if !condition {
		panic("check failed")
	}
}

func main() {
	dog := Dog{Animal: Animal{Name: "Rex"}, Tricks: []string{"sit"}}
	check(dog.Introduce() == "I am Rex" && dog.Name == "Rex")
	check(dog.Sound() == "woof" && dog.Animal.Sound() == "...")
}
```

## Pitfalls

- A method with a value receiver works on a copy, so its changes are lost. Use a pointer receiver to change the object.
- If a method has a pointer receiver, only the pointer satisfies the interface: pass `&value`.
- An interface that holds a nil pointer is itself not `nil`. Return a plain `nil` for "no error".
- Embedding is not inheritance: a `Dog` cannot be passed where an `Animal` struct is expected, and methods of `Animal` never call those of `Dog`.

## Notes

- Keep interfaces small, often with one method, and define them where they are used, not where they are implemented.
- Common advice: accept interfaces, return structs.
