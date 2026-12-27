---
slug: cpp-features
kind: concept
title: "C++ language features"
summary: "RAII, smart pointers, move semantics, templates, lambdas and the standard algorithms of C++."
type: language
aliases: []
prerequisites: [cpp-basics]
related: []
tags: [cpp]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Overview

The central idea of C++ is **RAII**: an object acquires a resource in its constructor and releases it in its destructor. Destructors run automatically at the end of the scope, also when an exception is thrown. That is why modern C++ needs no garbage collector and almost no `delete`.

## Syntax at a glance

| Feature | Example |
| --- | --- |
| Sole owner of an object | `auto node = std::make_unique<Node>();` |
| Shared owner | `auto image = std::make_shared<Image>();` |
| Hand over ownership | `std::move(node)` |
| Function template | `template <typename T> T largest(T a, T b)` |
| Concept, a rule for types | `template <std::integral T>` |
| Lambda | `[limit](int x) { return x < limit; }` |
| Capture everything by reference | `[&]` |
| Sort by a rule | `std::ranges::sort(items, {}, &Item::price);` |
| Lazy view | `values` piped into `std::views::filter(...)` |
| Several results | `auto [low, high] = limits(values);` |

## Examples

### RAII, smart pointers and moving

```cpp
#include <cassert>
#include <memory>
#include <string>
#include <utility>
#include <vector>

/// Writes to a log when it is created and when it is destroyed.
class Section {
public:
    Section(std::vector<std::string>& log, std::string name) : log_(log), name_(std::move(name)) {
        log_.push_back("start " + name_);
    }
    ~Section() { log_.push_back("end " + name_); }
    Section(const Section&) = delete;  // copying would write "end" twice
    Section& operator=(const Section&) = delete;

private:
    std::vector<std::string>& log_;
    std::string name_;
};

int main() {
    std::vector<std::string> log;
    {
        Section outer(log, "outer");
        auto inner = std::make_unique<Section>(log, "inner");
        std::unique_ptr<Section> owner = std::move(inner);  // ownership moves, nothing is copied
        assert(inner == nullptr && owner != nullptr);
    }  // both are destroyed here, in reverse order
    assert((log == std::vector<std::string>{"start outer", "start inner", "end inner", "end outer"}));

    auto first = std::make_shared<int>(5);
    auto second = first;  // shared_ptr counts its owners
    assert(first.use_count() == 2 && *second == 5);
}
```

### Templates and concepts

A template is a pattern. The compiler creates a separate, fully typed function for each type that you use.

```cpp
#include <cassert>
#include <concepts>
#include <string>
#include <vector>

/// Returns the largest item of a non-empty vector of any comparable type.
template <std::totally_ordered T>
T largest(const std::vector<T>& items) {
    T best = items.front();
    for (const T& item : items)
        if (best < item) best = item;
    return best;
}

/// Adds any number of values with a fold expression.
template <typename... Numbers>
auto sum(Numbers... numbers) {
    return (numbers + ... + 0);
}

/// Computed by the compiler when the argument is a constant.
constexpr long long factorial(int number) { return number <= 1 ? 1 : number * factorial(number - 1); }

int main() {
    assert(largest(std::vector{3, 9, 4}) == 9);
    assert(largest(std::vector<std::string>{"heap", "tree"}) == "tree");
    assert(sum(1, 2, 3) == 6 && sum() == 0);
    static_assert(factorial(10) == 3628800);  // checked while compiling
}
```

### Lambdas and standard algorithms

```cpp
#include <algorithm>
#include <cassert>
#include <functional>
#include <numeric>
#include <ranges>
#include <string>
#include <vector>

struct Student {
    std::string name;
    int marks;
};

/// Returns a function that remembers how often it was called.
std::function<int()> make_counter() {
    return [count = 0]() mutable { return ++count; };
}

int main() {
    std::vector<Student> students{{"Asha", 81}, {"Ravi", 67}, {"Meena", 92}};
    std::ranges::sort(students, std::greater{}, &Student::marks);  // best marks first
    assert(students.front().name == "Meena" && students.back().name == "Ravi");

    const int limit = 70;
    const auto passed = std::ranges::count_if(students, [limit](const Student& s) { return s.marks > limit; });
    assert(passed == 2);

    const std::vector<int> values{1, 2, 3, 4, 5, 6};
    int even_squares = 0;
    for (int square : values | std::views::filter([](int x) { return x % 2 == 0; })
                             | std::views::transform([](int x) { return x * x; }))
        even_squares += square;
    assert(even_squares == 4 + 16 + 36);
    assert(std::accumulate(values.begin(), values.end(), 0) == 21);

    auto counter = make_counter();
    counter();
    assert(counter() == 2);
}
```

## Pitfalls

- A lambda that captures by reference must not outlive the captured variables.
- After `std::move(x)`, only assign to `x` or destroy it; its content is unspecified for most types.
- Two `shared_ptr` objects that point at each other are never freed. Make one of them a `std::weak_ptr`.
- Create smart pointers with `make_unique` and `make_shared`, and never give one raw pointer to two owners.
- `std::remove` does not shrink a container. Use `std::erase(values, x)`.

## Notes

- **Rule of zero**: use members that manage themselves, such as `vector` and `unique_ptr`, and write no destructor at all.
- **Rule of five**: if you write a destructor, also decide about copying and moving (four more functions).
- `std::move` moves nothing by itself. It only marks the object as one that may be emptied.
