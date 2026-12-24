---
name: cpp-programming
description: >-
  Write, edit, review, or refactor C++ source, headers, and snippets. Apply C++
  conventions for RAII, value semantics, ownership, borrowed lifetimes,
  interfaces, error handling, and testing.
---

# C++ Programming Style

Make ownership, valid states, and failure behavior visible at the call site.
Check the project's C++ standard, compiler and standard library support, and
exception policy before choosing language features or library types. Match
nearby code when it establishes a convention.

## Formatting

Use the project's formatter and configuration on changed C++ files. Review
the diff after formatting. For standalone examples, use four-space indentation
and braces on every control-flow body.

## Naming

- Follow the project's naming conventions. In standalone examples, use
  `PascalCase` for types and functions, `camelCase` for variables, and
  `UPPER_SNAKE_CASE` for macros.
- Name state and sizes after what they represent, such as `remainingBytes` and
  `retryCount`. Prefer typed `constexpr` values for named constants.
- Name tests for observable behavior, such as `RejectsTrailingCharacters`.

## Types and ownership

- Prefer values and standard containers. Return computed results by value and
  let the compiler elide copies. Take a parameter by value when the function
  needs its own copy or consumes the argument.
- Use `const T&` for a required read-only borrow, `T&` for required mutation,
  and a raw pointer for a nullable borrow. Use `std::unique_ptr<T>` for exclusive
  ownership that needs indirection. Use `std::shared_ptr<T>` when independent
  owners genuinely share the lifetime. Confirm that shared ownership has no cycles.
- Use `std::string` and containers for owned storage. Use `std::string_view`
  (C++17) and `std::span` (C++20) for sized borrows. Trace each borrowed view,
  reference, pointer, or iterator back to its owner. Check destruction, temporary
  lifetimes, and invalidating mutations before returning or storing a borrow.
- Prefer scoped enums for distinct sets of states or errors. Use the API's size
  type for element counts and a fixed-width integer when the representation
  requires it. Check range before narrowing or converting a possibly negative
  value to an unsigned type.

## Interfaces and implementation

- Establish invariants during construction and initialize members with defaults
  or member initializer lists. Members initialize in declaration order. Use
  `explicit` for constructors that should prevent implicit conversion.
- Prefer RAII members so the compiler can provide the destructor and copy and
  move operations (the rule of zero). For a custom resource owner, decide how
  copying and moving affect ownership and preserve a safe moved-from state.
- Use `std::move` when passing an existing owner to an operation that takes
  ownership. After the move, use the source only as its contract permits.
  Return named local values directly so named return value optimization
  remains available.
- Keep implementation helpers local and make headers self-contained. Include
  the declarations each file uses directly. Prefer concrete types and composition
  by default. For runtime polymorphism, mark overrides with `override` and use
  a virtual destructor when deletion through the base type is supported.

## Error handling

- Prefer exception-free error handling. Avoid introducing new throws or
  exception types. When an existing API throws and handling is necessary,
  catch the specific exception where the code can recover or translate it
  into the project's error type.
- Use the project's error convention. Use `std::optional<T>` when a missing value
  is the only information a caller needs. When callers need a reason, use the
  project's result type or `std::expected<T, E>` if the C++23 library supports it.
- Keep failures visible with early returns and RAII. Translate low-level errors
  where you can add context. Log where the failure is handled or reported so
  propagating layers can preserve error details without duplicating logs.
- Let scope-bound objects release resources on every exit. At a C API boundary,
  use an existing wrapper or pair the acquired resource with its matching
  deleter immediately. Report failures from an explicit close or flush when
  they matter to the caller. Keep destructors non-throwing.

For example, the returned owner closes an input file when its lifetime ends.
An empty owner means the open failed.

```cpp
#include <cstdio>
#include <memory>

using InputFile = std::unique_ptr<std::FILE, decltype(&std::fclose)>;

[[nodiscard]] InputFile OpenInput(const char* path)
{
    return InputFile{std::fopen(path, "rb"), &std::fclose};
}
```

## Defensive programming

- Validate external data at the boundary, before indexing, allocating from
  input sizes, or mutating state. Check signedness, ranges, and remaining
  capacity before arithmetic. Use assertions for internal invariants and normal
  error handling for conditions callers can encounter.
- Check the operation's full success condition. A parser can consume a valid
  prefix and leave trailing input. A borrowed text range can contain embedded
  NULs and may lack a terminator. Validate and obtain terminated storage when
  passing text to an API that requires a C string.
- Stage changes in local values when the contract promises an unchanged result
  on failure. Commit after validation succeeds. Preserve any documented partial
  progress for callers that depend on it.
- At asynchronous boundaries, give queued work ownership of the data it needs
  or use a lifetime mechanism that prevents access after destruction. Review
  lambda captures, including `this`, and establish how pending work is stopped
  before its dependencies are destroyed.

This C++17 parser accepts only a complete unsigned decimal value. Malformed
input and values outside the type's range both produce an empty result.

```cpp
#include <charconv>
#include <optional>
#include <string_view>
#include <system_error>

[[nodiscard]] std::optional<unsigned> ParseRetryCount(std::string_view input)
{
    if (input.empty()) {
        return std::nullopt;
    }

    unsigned value{};
    const char* end = input.data() + input.size();
    const auto result = std::from_chars(input.data(), end, value);
    if (result.ec != std::errc{} || result.ptr != end) {
        return std::nullopt;
    }
    return value;
}
```

## Comments

Use names and types to explain what the code does. Keep comments that explain
non-obvious contracts, including borrow lifetimes, invalidation, ordering, and
platform constraints. Remove commented-out code.

## Platform branching

Keep platform APIs behind a small C++ interface with consistent ownership and
error contracts. Use platform-specific implementation files when the build
already selects them. If a conditional is needed in one file, group it around
the affected implementation so the common logic stays readable.

## Build and tests

- Build the affected targets under the project's supported C++ mode and run the
  focused tests. Exercise each new or changed platform implementation when
  available.
- Test observable behavior for success, valid boundaries, and reachable failures.
  Check result values and state after failure, including repeated calls or
  retries when the contract supports them.
- Use small fixtures or injected dependencies for filesystem, clock, and other
  nondeterministic behavior. For lifetime or concurrency changes, exercise
  destruction and shutdown paths and use the project's sanitizer targets when
  available.

## Quick checklist

- [ ] Follow project naming, formatting, and supported C++ features.
- [ ] Make ownership explicit and give every acquired resource a scope-bound owner.
- [ ] Check borrow lifetimes, invalidation, and asynchronous captures.
- [ ] Validate external input and preserve the promised error and state behavior.
- [ ] Build and test success, boundary, and failure paths.
