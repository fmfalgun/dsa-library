---
slug: csharp-features
kind: concept
title: "C# language features"
summary: "Delegates, lambdas, LINQ, iterators, async and await, records, pattern matching and extension methods in C#."
type: language
aliases: []
prerequisites: [csharp-basics]
related: []
tags: [csharp]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Overview

C# mixes object-oriented and functional programming. Three features shape everyday code: **LINQ** for querying collections, **async and await** for waiting without blocking a thread, and **records with pattern matching** for data.

## Syntax at a glance

| Feature | Example |
| --- | --- |
| Lambda | `x => x * 2` |
| Function type with a result | `Func<int, int>` (the last one is the result) |
| Function type without a result | `Action<string>` |
| Filter and transform | `items.Where(x => x > 0).Select(x => x * x)` |
| Iterator | `yield return value;` |
| Asynchronous method | `async Task<int> LoadAsync()` with `await` |
| Record | `record Point(int X, int Y);` |
| Changed copy | `point with { X = 5 }` |
| Type test with a name | `if (shape is Circle circle)` |
| Extension method | `static int Half(this int number)` in a static class |
| Event | `event Action<int>? Changed;` |
| Automatic release | `using var file = File.OpenRead(path);` |

## Examples

### Delegates, closures and LINQ

```csharp
Func<int, int, int> add = (first, second) => first + second;
Check(add(2, 3) == 5);

var next = MakeCounter();
next();
Check(next() == 2);

Student[] students = [new("Asha", 81, "CS"), new("Ravi", 67, "EE"), new("Meena", 92, "CS")];
var best = students.Where(student => student.Marks > 70).OrderByDescending(student => student.Marks).Select(student => student.Name);
Check(best.SequenceEqual(["Meena", "Asha"]));

var averages = students.GroupBy(student => student.Branch).ToDictionary(group => group.Key, group => group.Average(student => student.Marks));
Check(averages["CS"] == 86.5 && averages["EE"] == 67);

var numbers = new List<int> { 1, 2 };
var doubled = numbers.Select(number => number * 2); // a plan, not a result
numbers.Add(3);
Check(doubled.SequenceEqual([2, 4, 6])); // it runs here and sees the new item

// Returns a function that remembers how often it was called.
static Func<int> MakeCounter()
{
    var count = 0;
    return () => ++count;
}

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}

record Student(string Name, int Marks, string Branch);
```

### Iterators, async and extension methods

```csharp
Check(Fibonacci().Take(8).SequenceEqual([0, 1, 1, 2, 3, 5, 8, 13]));

var results = await Task.WhenAll(LoadAsync("a", 5), LoadAsync("b", 1)); // both wait at the same time
Check(results.SequenceEqual(["a loaded", "b loaded"]));
Check("level".IsPalindrome() && !"heap".IsPalindrome());

// Yields the Fibonacci numbers without end.
static IEnumerable<int> Fibonacci()
{
    var (current, following) = (0, 1);
    while (true)
    {
        yield return current; // pauses here until the next item is wanted
        (current, following) = (following, current + following);
    }
}

// Pretends to load something slowly without blocking a thread.
static async Task<string> LoadAsync(string name, int milliseconds)
{
    await Task.Delay(milliseconds);
    return $"{name} loaded";
}

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}

static class TextExtensions
{
    // Returns whether text reads the same in both directions; called like a method of string.
    public static bool IsPalindrome(this string text) => text.SequenceEqual(text.Reverse());
}
```

### Records and pattern matching

```csharp
var point = new Point(1, 2);
Check(point == new Point(1, 2)); // records compare their values
Check(point with { X = 5 } == new Point(5, 2) && point.ToString() == "Point { X = 1, Y = 2 }");

Check(Area(new Square(3)) == 9 && Area(new Rectangle(2, 5)) == 10);
Check(Place(new Point(0, 0)) == "origin" && Place(new Point(0, 7)) == "on an axis" && Place(point) == "elsewhere");

// Returns the area of any known shape.
static double Area(Shape shape) => shape switch
{
    Square { Side: var side } => side * side,
    Rectangle(var width, var height) => width * height,
    _ => throw new ArgumentException("unknown shape"),
};

// Describes where a point lies.
static string Place(Point point) => point switch
{
    (0, 0) => "origin",
    (0, _) or (_, 0) => "on an axis",
    _ => "elsewhere",
};

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}

record Point(int X, int Y);
abstract record Shape;
record Square(double Side) : Shape;
record Rectangle(double Width, double Height) : Shape;
```

## Pitfalls

- A LINQ query runs again each time it is read. Call `ToList()` to run it once and keep the result.
- `async void` hides errors. Return `Task`, except in event handlers.
- Do not block on a task with `.Result` or `.Wait()`; it can cause a deadlock. Use `await`.
- A lambda captures the variable, not its value. In a `for` loop, copy the counter into a new variable first.

## Notes

- `async` is about waiting, not about speed. For heavy calculations on several cores, use `Parallel.For` or `Task.Run`.
- `Span<T>` gives a view of part of an array without copying it.
- LINQ methods come from the namespace `System.Linq`, which new projects import automatically.
