---
slug: cpp-oop
kind: concept
title: "Object-oriented C++"
summary: "Classes, access control, constructors, inheritance, virtual functions, abstract classes and operators in C++."
type: language
aliases: []
prerequisites: [cpp-basics]
related: []
tags: [cpp, oop]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Overview

C++ supports all four ideas of object-oriented programming, and objects can live on the stack as plain values.

- **Encapsulation**: `private`, `protected` and `public`, enforced by the compiler.
- **Inheritance**: `class Circle : public Shape`.
- **Polymorphism**: only functions marked `virtual`, called through a pointer or a reference, are chosen at run time.
- **Abstraction**: a class with a function `= 0` is abstract.

A `struct` is the same as a `class`, except that its members are public by default.

## Syntax at a glance

| Task | C++ |
| --- | --- |
| Constructor with start values | `Account(int balance) : balance_(balance) {}` |
| No silent conversion | `explicit Account(int balance)` |
| Function that does not change the object | `int balance() const` |
| Destructor | `~Account()` |
| Abstract function | `virtual double area() const = 0;` |
| Replace a virtual function | `double area() const override` |
| No further inheritance | `class Circle final` |
| Shared by all objects | `static int count;` |
| Forbid copying | `Account(const Account&) = delete;` |
| Create all comparisons | `auto operator<=>(const Point&) const = default;` |

## Examples

### Encapsulation and constructors

```cpp
#include <cassert>
#include <stdexcept>
#include <string>
#include <utility>

/// A bank account whose balance can never become negative.
class Account {
public:
    explicit Account(std::string owner, int balance = 0) : owner_(std::move(owner)), balance_(balance) {
        if (balance < 0) throw std::invalid_argument("negative balance");
        ++created_;
    }

    /// Takes money out; throws std::runtime_error if there is not enough.
    void withdraw(int amount) {
        if (amount > balance_) throw std::runtime_error("not enough money");
        balance_ -= amount;
    }

    int balance() const { return balance_; }
    const std::string& owner() const { return owner_; }
    static int created() { return created_; }

private:
    std::string owner_;
    int balance_;
    inline static int created_ = 0;  // one variable for the whole class
};

int main() {
    Account account("Asha", 500);
    account.withdraw(200);
    assert(account.balance() == 300 && account.owner() == "Asha" && Account::created() == 1);
    bool refused = false;
    try {
        account.withdraw(1000);
    } catch (const std::runtime_error&) {
        refused = true;
    }
    assert(refused && account.balance() == 300);
}
```

### Abstract classes and virtual functions

```cpp
#include <cassert>
#include <memory>
#include <string>
#include <vector>

/// The common interface of all shapes.
class Shape {
public:
    virtual ~Shape() = default;  // needed to destroy a child through a Shape pointer
    virtual double area() const = 0;
    virtual std::string name() const { return "shape"; }
};

class Square final : public Shape {
public:
    explicit Square(double side) : side_(side) {}
    double area() const override { return side_ * side_; }
    std::string name() const override { return "square"; }

private:
    double side_;
};

class Triangle final : public Shape {
public:
    Triangle(double base, double height) : base_(base), height_(height) {}
    double area() const override { return base_ * height_ / 2; }

private:
    double base_, height_;
};

int main() {
    std::vector<std::unique_ptr<Shape>> shapes;
    shapes.push_back(std::make_unique<Square>(3));
    shapes.push_back(std::make_unique<Triangle>(4, 5));
    double total = 0;
    for (const auto& shape : shapes) total += shape->area();  // chosen at run time
    assert(total == 19);
    assert(shapes[0]->name() == "square" && shapes[1]->name() == "shape");
}
```

### Operators for your own types

```cpp
#include <cassert>
#include <compare>
#include <set>
#include <sstream>

struct Point {
    int x = 0, y = 0;

    /// Creates ==, <, > and the others, comparing x first and then y.
    auto operator<=>(const Point&) const = default;

    Point& operator+=(const Point& other) {
        x += other.x;
        y += other.y;
        return *this;
    }
};

/// Takes the first point as a copy, changes the copy and returns it.
Point operator+(Point first, const Point& second) { return first += second; }

/// Lets a point be written to any output stream.
std::ostream& operator<<(std::ostream& output, const Point& point) {
    return output << '(' << point.x << ", " << point.y << ')';
}

int main() {
    const Point sum = Point{1, 2} + Point{3, 4};
    assert((sum == Point{4, 6}) && (Point{1, 9} < Point{2, 0}));
    std::ostringstream text;
    text << sum;
    assert(text.str() == "(4, 6)");
    assert((std::set<Point>{{1, 1}, {1, 1}, {0, 5}}.size() == 2));
}
```

## Pitfalls

- Without a virtual destructor, deleting a child through a parent pointer is undefined behaviour.
- `Shape shape = square;` would copy only the parent part. This is called slicing; use pointers or references.
- Without `override`, a small typing mistake creates a new function instead of replacing the old one.
- Members are initialised in the order of their declaration, not in the order of the list.
- Do not call virtual functions in a constructor: the child part does not exist yet.

## Notes

- A virtual call goes through a table of function pointers (the vtable), so each object holds one hidden pointer.
- Multiple inheritance is allowed. If two parents share a grandparent, `virtual` inheritance keeps only one copy of it.
- Templates give polymorphism at compile time, without the cost of a virtual call.
