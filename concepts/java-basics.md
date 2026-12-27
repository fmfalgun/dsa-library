---
slug: java-basics
kind: concept
title: "Java basics"
summary: "Types, conditions, loops, methods, strings, arrays, collections and exceptions in Java."
type: language
aliases: []
prerequisites: []
related: []
tags: [java, language-basics]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Overview

Java is compiled to bytecode that runs on the Java Virtual Machine (JVM), with a garbage collector. A single file runs directly with `java Main.java`.

- Methods and variables live in classes. In a class, the program starts in `public static void main(String[] args)`.
- **Primitive types** (`int`, `long`, `double`, `boolean`, `char`) hold values. Everything else is a reference to an object.
- Arguments are always copied. For an object, the copied thing is the reference, so a method can change the object but not replace it for the caller.

## Syntax at a glance

| Task | Java |
| --- | --- |
| Variable with a found type | `var count = 5;` |
| Constant | `static final int LIMIT = 10;` |
| Print | `System.out.println("x = " + x);` |
| Read | `new Scanner(System.in).nextInt()` |
| Text to number | `Integer.parseInt(text)` |
| Array | `int[] values = {1, 2, 3};` with `values.length` |
| List | `List<Integer> list = new ArrayList<>();` |
| Fixed list | `List.of(1, 2, 3)` |
| Map | `Map<String, Integer> map = new HashMap<>();` |
| Loop over items | `for (int value : values)` |
| Compare text | `first.equals(second)` |
| Length of text and of a list | `text.length()` and `list.size()` |
| Choose by value | `switch (day) { case 6, 7 -> "weekend"; default -> "weekday"; }` |

## Examples

### Conditions, loops and strings

```java
public class Main {
    /** Returns the number of days of a month (1 to 12) in a normal year. */
    static int daysInMonth(int month) {
        return switch (month) {
            case 2 -> 28;
            case 4, 6, 9, 11 -> 30;
            case 1, 3, 5, 7, 8, 10, 12 -> 31;
            default -> throw new IllegalArgumentException("no such month: " + month);
        };
    }

    /** Returns text backwards. */
    static String reverse(String text) {
        StringBuilder reversed = new StringBuilder(); // joining with + in a loop would be slow
        for (int index = text.length() - 1; index >= 0; index--) reversed.append(text.charAt(index));
        return reversed.toString();
    }

    /** Throws when a condition does not hold. */
    static void check(boolean condition) {
        if (!condition) throw new AssertionError("check failed");
    }

    public static void main(String[] args) {
        check(daysInMonth(2) == 28 && daysInMonth(12) == 31);
        check(reverse("heap").equals("paeh"));
        check(7 / 2 == 3 && 7 / 2.0 == 3.5 && -7 % 3 == -1 && Math.floorMod(-7, 3) == 2);
        check(String.join("-", "a b c".split(" ")).equals("a-b-c"));
        check("%d items, %.2f".formatted(3, 0.5).startsWith("3 items"));
        String copy = new String("tree");
        check(copy.equals("tree") && copy != "tree"); // != compares references
    }
}
```

### Arrays and collections

```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

public class Main {
    /** Counts how often each word occurs. */
    static Map<String, Integer> countWords(String text) {
        Map<String, Integer> counts = new HashMap<>();
        for (String word : text.split(" ")) counts.merge(word, 1, Integer::sum);
        return counts;
    }

    /** Changes the caller's array, because only the reference is copied. */
    static void doubleAll(int[] values) {
        for (int index = 0; index < values.length; index++) values[index] *= 2;
    }

    /** Returns the sum of any number of values. */
    static int sum(int... values) {
        int total = 0;
        for (int value : values) total += value;
        return total;
    }

    /** Throws when a condition does not hold. */
    static void check(boolean condition) {
        if (!condition) throw new AssertionError("check failed");
    }

    public static void main(String[] args) {
        Map<String, Integer> counts = countWords("to be or not to be");
        check(counts.get("to") == 2 && counts.getOrDefault("maybe", 0) == 0);
        int[] values = {3, 1, 2};
        doubleAll(values);
        Arrays.sort(values);
        check(Arrays.equals(values, new int[] {2, 4, 6}) && sum(1, 2, 3) == 6 && sum() == 0);
        List<String> names = new ArrayList<>(List.of("Ravi", "Asha"));
        names.add("Meena");
        names.sort(null); // null means the natural order
        check(names.equals(List.of("Asha", "Meena", "Ravi")) && names.contains("Ravi"));
    }
}
```

### Exceptions and files

A **checked** exception, such as `IOException`, must be caught or declared with `throws`. An **unchecked** one, a subclass of `RuntimeException`, need not be.

```java
import java.io.BufferedReader;
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

public class Main {
    /** Returns the age in text; throws IllegalArgumentException if it is not sensible. */
    static int parseAge(String text) {
        int age = Integer.parseInt(text); // throws NumberFormatException, a kind of IllegalArgumentException
        if (age < 0 || age > 150) throw new IllegalArgumentException("unlikely age: " + age);
        return age;
    }

    /** Returns whether text is a sensible age. */
    static boolean isValidAge(String text) {
        try {
            parseAge(text);
            return true;
        } catch (IllegalArgumentException error) {
            return false;
        }
    }

    /** Returns the first line of a file; the reader is closed automatically. */
    static String firstLine(Path path) throws IOException {
        try (BufferedReader reader = Files.newBufferedReader(path)) {
            return reader.readLine();
        }
    }

    /** Throws when a condition does not hold. */
    static void check(boolean condition) {
        if (!condition) throw new AssertionError("check failed");
    }

    public static void main(String[] args) throws IOException {
        check(isValidAge("42") && !isValidAge("abc") && !isValidAge("900"));
        Path path = Files.createTempFile("notes", ".txt");
        try {
            Files.writeString(path, "one\ntwo\n");
            check(firstLine(path).equals("one") && Files.readAllLines(path).size() == 2);
        } finally {
            Files.delete(path); // runs in every case
        }
    }
}
```

## Pitfalls

- `==` on strings and other objects compares references. Use `equals`.
- `Integer` objects compared with `==` seem to work for small numbers and fail for large ones.
- `int` wraps around silently on overflow. Use `long` or `Math.addExact`.
- `list.remove(1)` removes the item at position 1, while `list.remove(Integer.valueOf(1))` removes the value 1.
- `List.of(...)` cannot be changed. Wrap it in `new ArrayList<>(...)`.
- Removing items inside a for-each loop throws `ConcurrentModificationException`. Use `removeIf`.

## Notes

- Names: `CamelCase` for classes, `camelCase` for methods and variables, `UPPER_CASE` for constants.
- For fast input in contests, use `BufferedReader` instead of `Scanner`.
- For stacks and queues, use `ArrayDeque`, not the old `Stack` class. `PriorityQueue` is a min-heap.
