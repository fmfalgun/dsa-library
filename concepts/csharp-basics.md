---
slug: csharp-basics
kind: concept
title: "C# basics"
summary: "Types, conditions, loops, methods, strings, collections, null safety and errors in C#."
type: language
aliases: []
prerequisites: []
related: []
tags: [csharp, language-basics]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Overview

C# is compiled to bytecode that runs on .NET, with a garbage collector. Create and run a project with `dotnet new console` and `dotnet run`. The syntax looks like C, but memory is managed and array access is checked.

- **Value types** (`int`, `double`, `bool`, `struct`) are copied on assignment.
- **Reference types** (`class`, `string`, arrays) are shared on assignment.
- With nullable checks on, `string` should never be null, while `string?` may be.

A small program needs no class: statements can stand directly in the file.

## Syntax at a glance

| Task | C# |
| --- | --- |
| Variable with a found type | `var count = 5;` |
| Constant | `const int Limit = 10;` |
| Print | `Console.WriteLine($"x = {x}");` |
| Read | `Console.ReadLine()` returns `string?` |
| Text to number | `int.Parse(text)` or `int.TryParse(text, out var n)` |
| Array | `int[] values = [1, 2, 3];` |
| List | `List<int> numbers = [1, 2, 3];` |
| Dictionary | `new Dictionary<string, int> { ["a"] = 1 }` |
| Loop over items | `foreach (var item in items)` |
| Last item and range | `values[^1]` and `values[1..3]` |
| Default for null | `name ?? "unknown"` |
| Access unless null | `person?.Name` |
| Choose by value | `x switch { 0 => "zero", _ => "other" }` |

## Examples

### Conditions, loops and strings

```csharp
Check(Describe(5) == "positive" && Describe(0) == "zero" && Describe(-5) == "negative");
Check(CountVowels("Education") == 5);

int[] values = [4, 9, 7];
var sum = 0;
for (var index = 0; index < values.Length; index++) sum += values[index];
Check(sum == 20 && values[^1] == 7 && values[..2].Length == 2);

var name = "Asha";
Check($"{name} has {sum / 3.0:F2}" == "Asha has 6.67");
Check(string.Join("-", "a b c".Split(' ')) == "a-b-c" && name == "Asha"); // == compares the text

// Returns a word for the sign of number.
static string Describe(int number) => number switch
{
    > 0 => "positive",
    0 => "zero",
    _ => "negative",
};

// Counts the vowels, ignoring upper and lower case.
static int CountVowels(string text)
{
    var count = 0;
    foreach (var letter in text.ToLowerInvariant())
        if ("aeiou".Contains(letter)) count++;
    return count;
}

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}
```

### Collections and ways to pass arguments

```csharp
var counts = new Dictionary<string, int>();
foreach (var word in "to be or not to be".Split(' '))
    counts[word] = counts.GetValueOrDefault(word) + 1;
Check(counts["to"] == 2 && !counts.ContainsKey("maybe"));

List<int> numbers = [3, 1, 2];
numbers.Add(9);
numbers.Sort();
Check(numbers.SequenceEqual([1, 2, 3, 9]));

int a = 1, b = 2;
Swap(ref a, ref b);
Check(a == 2 && b == 1);
var (low, high) = Limits(numbers);
Check(low == 1 && high == 9);
Check(Power(3) == 9 && Power(2, exponent: 5) == 32);

// Exchanges two variables of the caller; ref passes the variables themselves.
static void Swap(ref int first, ref int second) => (first, second) = (second, first);

// Returns two results as a tuple with names.
static (int Low, int High) Limits(List<int> items) => (items.Min(), items.Max());

// Returns number raised to a whole exponent, which defaults to 2.
static int Power(int number, int exponent = 2)
{
    var result = 1;
    for (var step = 0; step < exponent; step++) result *= number;
    return result;
}

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}
```

### Errors and missing values

```csharp
Check(ParseAge("42") == 42 && ParseAge("abc") == null);
var refused = false;
try
{
    ParseAge("900");
}
catch (ArgumentOutOfRangeException error) when (error.ParamName == "text")
{
    refused = true;
}
Check(refused);

string? nickname = null;
Check((nickname ?? "none") == "none" && nickname?.Length == null);
using (var reader = new StringReader("one\ntwo")) // closed at the end of the block
    Check(reader.ReadLine() == "one");

// Returns the age, null if text is not a number, and throws if the number is not sensible.
static int? ParseAge(string text)
{
    if (!int.TryParse(text, out var age)) return null;
    return age is >= 0 and <= 150 ? age : throw new ArgumentOutOfRangeException(nameof(text));
}

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}
```

## Pitfalls

- `7 / 2` is 3. Write `7 / 2.0` for 3.5.
- Whole numbers wrap around silently on overflow, unless the code is inside `checked`.
- Strings never change. Methods such as `Replace` return a new one, so use the result.
- Joining strings in a long loop is slow; use `StringBuilder`.
- Changing a list inside a `foreach` over it throws an exception.
- `double` is inexact. Use `decimal` for money.

## Notes

- Names: `PascalCase` for types, methods and properties, `camelCase` for local variables, `IName` for interfaces.
- `Queue<T>`, `Stack<T>`, `HashSet<T>`, `SortedDictionary<K, V>` and `PriorityQueue<T, P>` cover most of what coding rounds need.
