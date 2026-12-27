---
slug: python-oop
kind: concept
title: "Object-oriented Python"
summary: "Classes, attributes, inheritance, special methods, properties, dataclasses and abstract classes in Python."
type: language
aliases: []
prerequisites: [python-basics]
related: []
tags: [python, oop]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Overview

A class bundles data with the functions that work on it. The four usual ideas look like this in Python:

- **Encapsulation**: a leading underscore marks internal parts. It is a convention and is not enforced.
- **Inheritance**: `class Dog(Animal):`.
- **Polymorphism**: any object with the right methods works. This is called duck typing.
- **Abstraction**: `ABC` and `@abstractmethod` define what subclasses must provide.

Compared with C: think of a struct plus functions that take a pointer to it as their first parameter. That parameter is called `self`, and Python passes it automatically.

## Syntax at a glance

| Task | Python |
| --- | --- |
| Constructor | `def __init__(self, name):` |
| Attribute | `self.name = name` |
| Create an object | `dog = Dog("Rex")` |
| Call the parent's version | `super().__init__(name)` |
| Text form | `__str__` for users, `__repr__` for developers |
| Equality | `__eq__` |
| Operator `+` | `__add__` |
| `len(x)` and `x[i]` | `__len__` and `__getitem__` |
| Computed attribute | `@property` |
| Another way to construct | `@classmethod` |
| No access to the object | `@staticmethod` |
| Check a type | `isinstance(dog, Animal)` |

## Examples

### A class with a protected rule

```python
class Account:
    """A bank account whose balance can never become negative."""

    bank_name = "Study Bank"  # shared by all objects

    def __init__(self, owner: str, balance: int = 0):
        self.owner = owner
        self._balance = balance  # internal: change it only through methods

    @property
    def balance(self) -> int:
        """Return the balance; used like an attribute and not changeable from outside."""
        return self._balance

    def withdraw(self, amount: int) -> None:
        """Take money out; raise ValueError if there is not enough."""
        if amount > self._balance:
            raise ValueError("not enough money")
        self._balance -= amount

    @classmethod
    def from_text(cls, text: str) -> "Account":
        """Create an account from text such as 'Asha:500'."""
        owner, balance = text.split(":")
        return cls(owner, int(balance))


account = Account.from_text("Asha:500")
account.withdraw(200)
assert (account.owner, account.balance, Account.bank_name) == ("Asha", 300, "Study Bank")
try:
    account.balance = 1_000_000
except AttributeError:
    pass  # a property without a setter is read-only
assert account.balance == 300
```

### Inheritance, abstract classes and polymorphism

```python
import math
from abc import ABC, abstractmethod


class Shape(ABC):
    """The common interface of all shapes."""

    @abstractmethod
    def area(self) -> float:
        """Return the area."""

    def describe(self) -> str:
        """Shared code that relies on the subclass."""
        return f"{type(self).__name__} with area {self.area():.1f}"


class Circle(Shape):
    """A circle."""

    def __init__(self, radius: float):
        self.radius = radius

    def area(self) -> float:
        """Return the area of the circle."""
        return math.pi * self.radius ** 2


class Square(Shape):
    """A square."""

    def __init__(self, side: float):
        self.side = side

    def area(self) -> float:
        """Return the area of the square."""
        return self.side ** 2


assert [shape.describe() for shape in (Circle(1), Square(2))] == ["Circle with area 3.1", "Square with area 4.0"]
try:
    Shape()
    created = True
except TypeError:
    created = False  # an abstract class cannot be created
assert not created
```

### Special methods and dataclasses

A dataclass writes `__init__`, `__repr__` and `__eq__` for you. Special methods connect your class to operators and built-in functions.

```python
from dataclasses import dataclass, field


@dataclass(frozen=True, order=True)
class Point:
    """A point that cannot change, so it can be a dict key."""

    x: int
    y: int

    def __add__(self, other: "Point") -> "Point":
        """Return the sum for the operator +."""
        return Point(self.x + other.x, self.y + other.y)


@dataclass
class Playlist:
    """A collection that works with len, in and for."""

    name: str
    songs: list[str] = field(default_factory=list)  # a new list for each object

    def __len__(self) -> int:
        """Return the number of songs."""
        return len(self.songs)

    def __iter__(self):
        """Hand out the songs one by one."""
        return iter(self.songs)


assert Point(1, 2) + Point(3, 4) == Point(4, 6)
assert repr(Point(1, 2)) == "Point(x=1, y=2)" and Point(1, 9) < Point(2, 0)
assert {Point(0, 0): "origin"}[Point(0, 0)] == "origin"
playlist = Playlist("focus", ["rain", "piano"])
assert len(playlist) == 2 and "rain" in playlist and list(playlist) == ["rain", "piano"]
```

## Pitfalls

- Forgetting `self` in the parameter list gives an error about the number of arguments.
- A list written directly in the class body is shared by all objects. Create it in `__init__`.
- If you define `__eq__` without `__hash__`, objects can no longer be used in sets or as dict keys.
- A subclass with its own `__init__` must call `super().__init__(...)`, or the parent's attributes are missing.
- Two leading underscores rename the attribute to avoid clashes in subclasses. They do not make it private.

## Notes

- With several parent classes, Python searches them in the method resolution order, visible as `ClassName.__mro__`.
- `typing.Protocol` describes an interface by its methods, without inheritance.
- Prefer composition, an object that holds another one, when "is a" does not sound right.
