---
slug: cpp-basics
kind: concept
title: "C++ basics"
summary: "Types, references, strings, vectors, loops, functions and errors in modern C++, with the differences from C."
type: language
aliases: []
prerequisites: []
related: []
tags: [cpp, language-basics]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Overview

C++ keeps almost all of C and adds safer tools on top. Compile with `g++ -std=c++20 -Wall -Wextra file.cpp -o app`. In modern C++ you rarely write `malloc`, `free`, raw arrays or `char *`:

- `std::vector` replaces arrays that grow, and `std::string` replaces `char *`.
- **References** (`int&`) replace many pointers. A reference is another name for an existing variable and is never null.
- `auto` lets the compiler find the type.

## Syntax at a glance

| Task | C++ |
| --- | --- |
| Print | `std::cout << "x = " << x << '\n';` |
| Read | `std::cin >> number;` or `std::getline(std::cin, line);` |
| Let the compiler find the type | `auto total = 0.0;` |
| Constant known when compiling | `constexpr int limit = 100;` |
| Text | `std::string name = "Asha";` |
| Growing array | `std::vector<int> values{1, 2, 3};` |
| Add at the end | `values.push_back(4);` |
| Loop over items | `for (int value : values)` |
| Loop and change items | `for (int& value : values)` |
| Read-only parameter without a copy | `const std::string& text` |
| Parameter that is changed | `int& counter` |
| Sorted map and hash map | `std::map` and `std::unordered_map` |
| Null pointer | `nullptr` |
| Signal an error | `throw std::invalid_argument("reason");` |

## Examples

### References, strings and vectors

```cpp
#include <cassert>
#include <string>
#include <vector>

/// Exchanges two variables of the caller; no pointers needed.
void swap_values(int& first, int& second) {
    int saved = first;
    first = second;
    second = saved;
}

/// Joins the words; const& avoids copying the vector.
std::string join(const std::vector<std::string>& words, const std::string& separator = " ") {
    std::string joined;
    for (const std::string& word : words) {
        if (!joined.empty()) joined += separator;
        joined += word;
    }
    return joined;
}

int main() {
    int a = 1, b = 2;
    swap_values(a, b);
    assert(a == 2 && b == 1);
    assert(join({"red", "green"}) == "red green" && join({"x", "y"}, "-") == "x-y");

    std::vector<int> values{1, 2, 3};
    for (int& value : values) value *= 10;  // without &, only a copy would change
    values.push_back(40);
    std::vector<int> copy = values;  // copies all items, unlike in Python or Java
    copy[0] = 0;
    assert(values[0] == 10 && values.size() == 4 && values.back() == 40);
}
```

### Maps, structured bindings and overloading

```cpp
#include <cassert>
#include <map>
#include <sstream>
#include <string>

/// Counts how often each word occurs in a text.
std::map<std::string, int> count_words(const std::string& text) {
    std::map<std::string, int> counts;
    std::istringstream words(text);
    for (std::string word; words >> word;) ++counts[word];  // a missing key starts at 0
    return counts;
}

/// Two functions may share a name if their parameters differ.
int area(int side) { return side * side; }
int area(int width, int height) { return width * height; }

int main() {
    const auto counts = count_words("to be or not to be");
    assert(counts.at("to") == 2 && counts.count("maybe") == 0);
    std::string order;
    for (const auto& [word, count] : counts) order += word + std::to_string(count) + " ";
    assert(order == "be2 not1 or1 to2 ");  // std::map keeps its keys sorted
    if (auto found = counts.find("or"); found != counts.end()) assert(found->second == 1);
    assert(area(3) == 9 && area(3, 4) == 12);
}
```

### Errors with exceptions

```cpp
#include <cassert>
#include <optional>
#include <stdexcept>
#include <string>

/// Returns the age in text; throws std::invalid_argument if it is not sensible.
int parse_age(const std::string& text) {
    const int age = std::stoi(text);  // throws std::invalid_argument for "abc"
    if (age < 0 || age > 150) throw std::invalid_argument("unlikely age: " + text);
    return age;
}

/// The same without an exception: an empty result means "no valid age".
std::optional<int> try_parse_age(const std::string& text) {
    try {
        return parse_age(text);
    } catch (const std::exception&) {  // catch by const reference
        return std::nullopt;
    }
}

int main() {
    assert(try_parse_age("42") == 42);
    assert(!try_parse_age("abc") && !try_parse_age("900"));
    assert(try_parse_age("abc").value_or(-1) == -1);
}
```

## Pitfalls

- `values[10]` is not checked. `values.at(10)` throws an exception instead.
- `counts[key]` on a map creates a missing key. Use `find`, `count` or `contains` to only look.
- Adding to a vector can move its items, so earlier pointers, references and iterators become invalid.
- `for (auto item : items)` copies each item. Use `const auto&` for large ones.
- `values.size() - 1` is a huge number when the vector is empty, because sizes are unsigned.
- Never return a reference to a local variable.

## Notes

- `using namespace std;` saves typing in contests, but causes name clashes in larger programs.
- For fast input in contests, call `std::ios::sync_with_stdio(false);` and `std::cin.tie(nullptr);` first.
- `'\n'` is faster than `std::endl`, which also flushes the output each time.
