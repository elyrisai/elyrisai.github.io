+++
title = "constexpr functions can run at compile time"
date = 2026-12-20T10:00:00+05:30
tags = ["c++", "programming"]
summary = "a quick note on constexpr and compile-time evaluation in c++."
+++

Marking a function `constexpr` means it *can* be evaluated at compile time when called with constant expressions.

```cpp
constexpr int square(int x) {
    return x * x;
}

constexpr int n = square(5); // evaluated at compile time
```

If the arguments aren't constant expressions, the same function can still run at runtime. Since C++20, `consteval` can be used when compile-time evaluation is required.
