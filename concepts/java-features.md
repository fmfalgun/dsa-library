---
slug: java-features
kind: concept
title: "Java language features"
summary: "Generics, lambdas, streams, records, sealed types, pattern matching, Optional and threads in Java."
type: language
aliases: []
prerequisites: [java-basics]
related: []
tags: [java]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Overview

Modern Java is much shorter than its reputation. **Lambdas and streams** (Java 8), **records** (16), **sealed types** (17) and **pattern matching for switch** (21) removed most of the repetitive code.

A lambda in Java is an object of a **functional interface**, which is an interface with exactly one abstract method.

## Syntax at a glance

| Feature | Example |
| --- | --- |
| Lambda | `x -> x * 2` |
| Method reference | `String::length` |
| Function with a result | `Function<String, Integer>`, called with `apply` |
| Test | `Predicate<Integer>`, called with `test` |
| Without a result | `Consumer<String>`, called with `accept` |
| Without a parameter | `Supplier<Integer>`, called with `get` |
| Stream | `list.stream().filter(...).map(...).toList()` |
| Generic method | `static <T> T first(List<T> items)` |
| Limited type | `<T extends Comparable<T>>` |
| Record | `record Point(int x, int y) {}` |
| Type test with a name | `if (shape instanceof Circle circle)` |
| Text over several lines | `"""` before and after the text |
| Value that may be missing | `Optional<String>` |

## Examples

### Lambdas, closures and streams

```java
import java.util.Comparator;
import java.util.List;
import java.util.Map;
import java.util.function.Function;
import java.util.stream.Collectors;
import java.util.stream.IntStream;

public class Main {
    record Student(String name, int marks, String branch) {}

    /** Returns a function that adds amount; the lambda remembers it. */
    static Function<Integer, Integer> adder(int amount) {
        return number -> number + amount;
    }

    /** Throws when a condition does not hold. */
    static void check(boolean condition) {
        if (!condition) throw new AssertionError("check failed");
    }

    public static void main(String[] args) {
        check(adder(5).andThen(number -> number * 2).apply(1) == 12);

        List<Student> students = List.of(
                new Student("Asha", 81, "CS"), new Student("Ravi", 67, "EE"), new Student("Meena", 92, "CS"));
        List<String> best = students.stream()
                .filter(student -> student.marks() > 70)
                .sorted(Comparator.comparingInt(Student::marks).reversed())
                .map(Student::name)
                .toList();
        check(best.equals(List.of("Meena", "Asha")));

        Map<String, Double> averages = students.stream()
                .collect(Collectors.groupingBy(Student::branch, Collectors.averagingInt(Student::marks)));
        check(averages.get("CS") == 86.5);
        check(IntStream.rangeClosed(1, 5).filter(number -> number % 2 == 1).sum() == 9);
    }
}
```

### Generics and Optional

```java
import java.util.List;
import java.util.Optional;

public class Main {
    /** Returns the largest item of any comparable type, or empty for an empty list. */
    static <T extends Comparable<T>> Optional<T> largest(List<T> items) {
        T best = null;
        for (T item : items) {
            if (best == null || item.compareTo(best) > 0) best = item;
        }
        return Optional.ofNullable(best);
    }

    /** Accepts a list of any number type: "? extends" means that items are only read. */
    static double total(List<? extends Number> numbers) {
        double sum = 0;
        for (Number number : numbers) sum += number.doubleValue();
        return sum;
    }

    /** Throws when a condition does not hold. */
    static void check(boolean condition) {
        if (!condition) throw new AssertionError("check failed");
    }

    public static void main(String[] args) {
        check(largest(List.of(3, 9, 4)).get() == 9);
        check(largest(List.of("heap", "tree")).map(String::length).orElse(0) == 4);
        check(largest(List.<Integer>of()).isEmpty());
        check(total(List.of(1, 2)) == 3 && total(List.of(0.5, 1.5)) == 2);
    }
}
```

### Records, sealed types and pattern matching

```java
public class Main {
    /** Only the listed types may implement this interface. */
    sealed interface Shape permits Circle, Rectangle {}

    record Circle(double radius) implements Shape {
        /** Checks the value before it is stored. */
        Circle {
            if (radius < 0) throw new IllegalArgumentException("negative radius");
        }
    }

    record Rectangle(double width, double height) implements Shape {}

    /** The compiler checks that every shape is handled, so no default is needed. */
    static double area(Shape shape) {
        return switch (shape) {
            case Circle circle -> Math.PI * circle.radius() * circle.radius();
            case Rectangle(double width, double height) when width == height -> width * width;
            case Rectangle(double width, double height) -> width * height;
        };
    }

    /** Throws when a condition does not hold. */
    static void check(boolean condition) {
        if (!condition) throw new AssertionError("check failed");
    }

    public static void main(String[] args) {
        check(area(new Rectangle(2, 5)) == 10 && Math.round(area(new Circle(1)) * 100) == 314);
        check(new Rectangle(2, 5).equals(new Rectangle(2, 5))); // records compare their values
        check(new Circle(1).toString().equals("Circle[radius=1.0]"));
        Object value = "tree";
        check(value instanceof String text && text.length() == 4);
    }
}
```

### Threads

```java
import java.util.List;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.Future;
import java.util.concurrent.atomic.AtomicInteger;

public class Main {
    /** Throws when a condition does not hold. */
    static void check(boolean condition) {
        if (!condition) throw new AssertionError("check failed");
    }

    public static void main(String[] args) throws Exception {
        AtomicInteger counter = new AtomicInteger(); // a plain int would lose updates
        try (ExecutorService workers = Executors.newFixedThreadPool(4)) {
            Future<Integer> answer = workers.submit(() -> 6 * 7);
            for (int job = 0; job < 100; job++) workers.submit(counter::incrementAndGet);
            check(answer.get() == 42); // waits for the result
        } // closing waits for all jobs
        check(counter.get() == 100);
        check(List.of(1, 2, 3).parallelStream().mapToInt(Integer::intValue).sum() == 6);
    }
}
```

## Pitfalls

- A lambda can only use local variables that never change after their first assignment.
- A stream can be used once. Create a new one for a second pass.
- Generics know nothing about their type at run time (type erasure), so `new T()` and `List<int>` are impossible.
- `Optional.get()` on an empty value throws. Prefer `orElse` or `map`.
- Several threads changing the same variable need `synchronized`, a lock or an atomic type.

## Notes

- Virtual threads (Java 21) make it cheap to have thousands of waiting tasks: `Executors.newVirtualThreadPerTaskExecutor()`.
- Rule for wildcards: `? extends T` when you read from a collection, `? super T` when you write into it.
