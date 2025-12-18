# Go Unit Tests — Practical Revision Notes

> Based on Practical Go Lessons — Chapter 19  
> Focused on Go’s testing conventions, tooling, and idioms  
> Not general theory — only what matters in Go

---

## What Unit Testing Means in Go

Unit testing in Go is about writing small test functions that verify the behavior of individual units of code — usually one function or method.  
These tests live **next to the code they test** and are run with Go’s built-in tooling. :contentReference[oaicite:1]{index=1}

---

## File Naming Convention

Go recognizes tests based on **file names**:

```

something_test.go

````

Put tests for a package in the *same directory* as the package.  
Test files usually belong to the **same package** (or `<pkg>_test` package) depending on whether you want to test internal details or only the public API.

---

## Test Function Signature

A test function must:

- start with `Test`
- take `*testing.T` as its only argument

Example:
```go
func TestAdd(t *testing.T) {
    got := Add(2, 3)
    want := 5
    if got != want {
        t.Errorf("Add(2,3) = %d; want %d", got, want)
    }
}
````

Go detects these by name and runs them automatically. ([DEV Community][2])

---

## Running Tests

To run all tests in the current module:

```bash
go test ./...
```

To run tests in a specific package:

```bash
go test ./pkg/path
```

Flags:

* `-v` → verbose output
* `-run` → run only matching tests
* `-failfast` → stop on first failure

---

## Table-Driven Tests (Idiomatic Go Style)

Instead of repeating similar test code, use a **table of cases**:

```go
tests := []struct {
    name string
    a, b int
    want int
}{
    {"both positive", 2, 3, 5},
    {"zero", 0, 5, 5},
}

for _, tc := range tests {
    t.Run(tc.name, func(t *testing.T) {
        got := Add(tc.a, tc.b)
        if got != tc.want {
            t.Errorf("got %d; want %d", got, tc.want)
        }
    })
}
```

This pattern:

* improves readability
* isolates test cases
* works with subtests (`t.Run`)

---

## Assertions and Errors

Go’s testing package doesn’t include built-in assertions like some frameworks do.
You typically write simple checks with `if` statements and call:

* `t.Errorf` → record failure and continue
* `t.Fatal` / `t.Fatalf` → fail immediately and stop the test

Some teams use assertion helper libraries, but idiomatic Go tests stay simple and explicit. ([DEV Community][2])

---

## Test Setup and Teardown

Use normal functions or `t.Cleanup` to reset state:

```go
func TestSomething(t *testing.T) {
    setup()
    t.Cleanup(teardown)
    // test logic...
}
```

This keeps shared setup code concise and ensures cleanup always runs.

---

## Test Parallelism

Go can run tests in parallel with:

```go
t.Parallel()
```

This is useful for independent tests and large suites, but be careful with shared state.

---

## Code Coverage

Go supports coverage reports:

```bash
go test -cover
```

This tells you how much of your code was exercised by tests.

---

## Two Modes of `go test`

1. **Normal mode** — just run tests
2. **Benchmark mode** — run with `go test -bench .` (covered elsewhere)

Mixing both in one suite is common.
(`_test.go` files can include both tests and benchmarks.)([Scribd][3])

---

## Where to Put Tests

Place tests in the **same package** as the code they test, so they can:

* see package internals
* test private functions if needed

Alternatively, use the `<pkg>_test` package name to:

* test only the public API
* enforce API-level tests

---

## Why Unit Testing Matters

Unit tests help by:

* validating expected behavior in isolation
* preventing regressions as code evolves
* documenting how code *should* behave
* giving fast feedback to developers

Since Go has testing built-in, writing and running tests is easy and consistent across projects. ([Practical Go Lessons][1])

---

## Common Patterns and Best Practices

### Table-Driven Tests

Already shown above — essential Go pattern.

### Subtests

Group related subcases with `t.Run` for clarity and reporting.

### Minimal and Fast Tests

Unit tests should be:

* focused
* isolated
* quick to run

Avoid external dependencies (databases, network) — use mocks or fakes.

---

## Useful Commands

| Command                | Purpose                    |
| ---------------------- | -------------------------- |
| `go test ./...`        | Run all tests recursively  |
| `go test -v`           | Verbose output             |
| `go test -cover`       | Report code coverage       |
| `go test -run <regex>` | Run tests matching pattern |

