---
slug: csharp-oop
kind: concept
title: "Object-oriented C#"
summary: "Classes, properties, inheritance, interfaces, abstract classes, generics and structs in C#."
type: language
aliases: []
prerequisites: [csharp-basics]
related: []
tags: [csharp, oop]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Overview

C# was designed around classes.

- **Encapsulation**: `private` is the default for members, and **properties** control reading and writing.
- **Inheritance**: one parent class at most, but any number of interfaces.
- **Polymorphism**: only methods marked `virtual` or `abstract` can be replaced, with `override`.
- **Abstraction**: `interface` for a contract, `abstract class` for a contract with shared code.

## Syntax at a glance

| Task | C# |
| --- | --- |
| Property | `public string Name { get; private set; }` |
| Set only while creating | `public int Id { get; init; }` |
| Must be set while creating | `public required string Name { get; init; }` |
| Computed property | `public int Area => Width * Height;` |
| Constructor in the class header | `class Point(int x, int y)` |
| Inherit and implement | `class Dog : Animal, IRunner` |
| Call the parent's version | `base.Describe()` |
| No further inheritance | `sealed class` |
| Generic type with a rule | `class Box<T> where T : IComparable<T>` |
| Type copied by value | `readonly struct` |

| Access | Visible in |
| --- | --- |
| `private` | the same class |
| `protected` | the class and its children |
| `internal` | the same project |
| `public` | everywhere |

## Examples

### Encapsulation with properties

```csharp
var account = new Account("Asha", 500);
account.Withdraw(200);
Check(account.Balance == 300 && account.Owner == "Asha" && Account.Created == 1);
var refused = false;
try
{
    account.Withdraw(1000);
}
catch (InvalidOperationException)
{
    refused = true;
}
Check(refused && account.Balance == 300);

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}

// A bank account whose balance can never become negative.
class Account
{
    public string Owner { get; }
    public int Balance { get; private set; } // readable everywhere, changeable only here
    public static int Created { get; private set; }

    // Opens an account; the start balance must not be negative.
    public Account(string owner, int balance = 0)
    {
        ArgumentOutOfRangeException.ThrowIfNegative(balance);
        (Owner, Balance) = (owner, balance);
        Created++;
    }

    // Takes money out; throws if there is not enough.
    public void Withdraw(int amount)
    {
        if (amount > Balance) throw new InvalidOperationException("not enough money");
        Balance -= amount;
    }
}
```

### Abstract classes, interfaces and polymorphism

```csharp
Shape[] shapes = [new Square(3), new Circle(1)];
Check(shapes[0].Describe() == "Square: 9.0" && shapes[1].Describe() == "Circle: 3.1");
Check(shapes.OfType<IResizable>().Count() == 1);
IResizable resizable = new Square(2);
resizable.Resize(3);
Check(((Square)resizable).Area == 36);

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}

// A contract without data: what a type can do.
interface IResizable
{
    void Resize(double factor);
}

// Shared code plus parts that every child must provide.
abstract class Shape
{
    public abstract double Area { get; }

    // Uses the child's version of Area.
    public virtual string Describe() => FormattableString.Invariant($"{GetType().Name}: {Area:F1}");
}

class Square(double side) : Shape, IResizable
{
    private double side = side;

    public override double Area => side * side;

    // Multiplies the side by factor.
    public void Resize(double factor) => side *= factor;
}

sealed class Circle(double radius) : Shape
{
    public override double Area => Math.PI * radius * radius;
}
```

### Generics, operators and equality

```csharp
var highest = new Highest<int>();
foreach (var value in new[] { 3, 9, 4 }) highest.Offer(value);
Check(highest.Value == 9);

var sum = new Money(150) + new Money(75);
Check(sum == new Money(225) && sum.ToString() == "2.25");
Check(new HashSet<Money> { new(1), new(1), new(2) }.Count == 2);

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}

// Remembers the largest offered value of any comparable type.
class Highest<T> where T : struct, IComparable<T>
{
    public T? Value { get; private set; }

    // Keeps candidate if it is larger than the current value.
    public void Offer(T candidate)
    {
        if (Value is not { } current || candidate.CompareTo(current) > 0) Value = candidate;
    }
}

// A small value: copied on assignment, compared by content.
readonly record struct Money(int Cents)
{
    public static Money operator +(Money first, Money second) => new(first.Cents + second.Cents);

    public override string ToString() => $"{Cents / 100}.{Cents % 100:D2}";
}
```

## Pitfalls

- Two objects of a normal class are equal only if they are the same object. Override `Equals` and `GetHashCode`, or use a record.
- A method in the child with the same name but without `override` only hides the parent's method.
- Do not call virtual methods in a constructor: the child's constructor has not run yet.
- A struct is copied on assignment, so changing the copy leaves the original as it was. Keep structs small and unchangeable.

## Notes

- Choose an interface when unrelated types share an ability, and an abstract class when related types share code.
- Classes that hold files or connections implement `IDisposable` and are used with `using`.
