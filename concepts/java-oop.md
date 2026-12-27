---
slug: java-oop
kind: concept
title: "Object-oriented Java"
summary: "Classes, encapsulation, inheritance, interfaces, abstract classes, equality and enums in Java."
type: language
aliases: []
prerequisites: [java-basics]
related: []
tags: [java, oop]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Overview

Java is built around classes.

- **Encapsulation**: `private` fields with public methods.
- **Inheritance**: `extends` for one parent class, `implements` for any number of interfaces.
- **Polymorphism**: every normal method can be replaced by a child, and the version is chosen at run time by the real type of the object.
- **Abstraction**: `interface` and `abstract class`.

Every class inherits from `Object`, which provides `toString`, `equals` and `hashCode`.

## Syntax at a glance

| Task | Java |
| --- | --- |
| Constructor | `Account(String owner) { this.owner = owner; }` |
| Field set only once | `private final String owner;` |
| Call the parent's constructor | `super(name);` |
| Call the parent's method | `super.describe()` |
| Replace a method | `@Override` above it |
| Shared by all objects | `static` |
| No inheritance or replacement | `final` |
| Interface method with code | `default void log() { ... }` |
| Fixed set of objects | `enum Level { LOW, HIGH }` |

| Access | Visible in |
| --- | --- |
| `private` | the same class |
| no word | the same package |
| `protected` | the package and children |
| `public` | everywhere |

## Examples

### Encapsulation

```java
public class Main {
    /** A bank account whose balance can never become negative. */
    static class Account {
        private static int created = 0; // one variable for the whole class
        private final String owner;
        private int balance;

        Account(String owner, int balance) {
            if (balance < 0) throw new IllegalArgumentException("negative balance");
            this.owner = owner;
            this.balance = balance;
            created++;
        }

        /** A second constructor that calls the first one. */
        Account(String owner) {
            this(owner, 0);
        }

        /** Takes money out; throws if there is not enough. */
        void withdraw(int amount) {
            if (amount > balance) throw new IllegalStateException("not enough money");
            balance -= amount;
        }

        int getBalance() {
            return balance;
        }

        String getOwner() {
            return owner;
        }
    }

    /** Throws when a condition does not hold. */
    static void check(boolean condition) {
        if (!condition) throw new AssertionError("check failed");
    }

    public static void main(String[] args) {
        Account account = new Account("Asha", 500);
        account.withdraw(200);
        check(account.getBalance() == 300 && account.getOwner().equals("Asha"));
        check(new Account("Ravi").getBalance() == 0 && Account.created == 2);
    }
}
```

### Interfaces, abstract classes and polymorphism

```java
import java.util.List;

public class Main {
    /** What a type can do, without saying how. */
    interface Resizable {
        void resize(double factor);

        /** Shared code based on the abstract method. */
        default void doubleSize() {
            resize(2);
        }
    }

    /** Shared code plus parts that every child must provide. */
    abstract static class Shape {
        abstract double area();

        /** Uses the child's version of area. */
        String describe() {
            return getClass().getSimpleName() + ": " + Math.round(area());
        }
    }

    static class Square extends Shape implements Resizable {
        private double side;

        Square(double side) {
            this.side = side;
        }

        @Override
        double area() {
            return side * side;
        }

        @Override
        public void resize(double factor) {
            side *= factor;
        }
    }

    static final class Circle extends Shape {
        private final double radius;

        Circle(double radius) {
            this.radius = radius;
        }

        @Override
        double area() {
            return Math.PI * radius * radius;
        }

        @Override
        String describe() {
            return "Round " + super.describe();
        }
    }

    /** Throws when a condition does not hold. */
    static void check(boolean condition) {
        if (!condition) throw new AssertionError("check failed");
    }

    public static void main(String[] args) {
        Square square = new Square(3);
        List<Shape> shapes = List.of(square, new Circle(1));
        check(shapes.get(0).describe().equals("Square: 9") && shapes.get(1).describe().equals("Round Circle: 3"));
        square.doubleSize();
        check(square.area() == 36 && shapes.get(0) instanceof Resizable);
    }
}
```

### Equality, ordering and enums

```java
import java.util.HashSet;
import java.util.List;
import java.util.Objects;
import java.util.Set;
import java.util.TreeSet;

public class Main {
    /** A version number with its own equality and order. */
    static final class Version implements Comparable<Version> {
        private final int major;
        private final int minor;

        Version(int major, int minor) {
            this.major = major;
            this.minor = minor;
        }

        @Override
        public boolean equals(Object other) {
            return other instanceof Version version && major == version.major && minor == version.minor;
        }

        @Override
        public int hashCode() { // equal objects must have equal hash codes
            return Objects.hash(major, minor);
        }

        @Override
        public int compareTo(Version other) {
            return major != other.major ? Integer.compare(major, other.major) : Integer.compare(minor, other.minor);
        }
    }

    /** An enum can have fields and methods. */
    enum Planet {
        EARTH(9.8), MOON(1.6);

        private final double gravity;

        Planet(double gravity) {
            this.gravity = gravity;
        }

        /** Returns the weight in newtons of a mass in kilograms. */
        double weightOf(double mass) {
            return mass * gravity;
        }
    }

    /** Throws when a condition does not hold. */
    static void check(boolean condition) {
        if (!condition) throw new AssertionError("check failed");
    }

    public static void main(String[] args) {
        Set<Version> versions = new HashSet<>(List.of(new Version(1, 2), new Version(1, 10)));
        check(versions.contains(new Version(1, 2)));
        check(new TreeSet<>(versions).getLast().equals(new Version(1, 10)));
        check(Planet.valueOf("MOON").weightOf(10) == 16 && Planet.values().length == 2);
    }
}
```

## Pitfalls

- `equals` without `hashCode` breaks `HashMap` and `HashSet`: equal objects are not found.
- Without `@Override`, a small typing mistake creates a new method instead of replacing the old one.
- Fields and `static` methods are not polymorphic; the declared type decides.
- A constructor should not call methods that a child can replace: the child's fields are not set yet.
- Returning an internal list lets callers change it. Return `List.copyOf(items)`.

## Notes

- **Overloading** means the same name with different parameters, chosen by the compiler. **Overriding** means that a child replaces a method, chosen at run time.
- A record is the short way to write a class that only holds unchangeable data.
- Choose an interface when unrelated classes share an ability, and an abstract class when related classes share fields and code.
