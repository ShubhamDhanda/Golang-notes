Here’s a **stand-alone, clean and practical Markdown file** capturing **everything important** from *Practical Go Lessons — Chapter 13: Types* that’s worth storing in your notes (and skipping generic background you already know). ([Practical Go Lessons][1])

---

## `types.md`

````md
# Go Types — Practical Revision Notes

> Based on Practical Go Lessons — Chapter 13  
> These notes focus on the Go-specific insights about types you’ll want to remember later.

---

## What a “type” *really* is in Go

In Go, a **type** describes:
- the **set of values** a variable can hold, and
- the **operations** you can perform on those values.

Types are central to the language design — they aren’t just labels, they determine:
- memory layout  
- compile-time correctness  
- what methods a value has  
- how values interact

Go’s type system is **static and strict** (
no implicit conversions), yet expressive. :contentReference[oaicite:1]{index=1}

---

## Built-in (predeclared) types

Go has a set of **predeclared types**, such as: :contentReference[oaicite:2]{index=2}

### Numeric types

**Integers**
- `int`, `int8`, `int16`, `int32`, `int64`
- `uint`, `uint8`, `uint16`, `uint32`, `uint64`

**Floating point**
- `float32`, `float64`

**Other numeric**
- `complex64`, `complex128` (complex numbers)

**Aliases**
- `byte` (alias for `uint8`)
- `rune` (alias for `int32` representing a Unicode code point)

---

## Composite types

These are types built from other types: :contentReference[oaicite:3]{index=3}

- **Arrays**: `[N]T` — fixed-length sequence of `T`
- **Slices**: dynamic view over an array (`[]T`)
- **Maps**: `map[K]V` — key → value
- **Structs**: `struct{...}` — grouped named fields
- **Pointers**: `*T` — reference to a value
- **Functions**: `func(...) ...`
- **Channels**: `chan T`

These composite types form the base of nearly all Go programs.

---

## Named types vs underlying types

In Go you *can* define new types based on existing ones:

```go
type Age int
````

This creates a **distinct type**, even though its underlying representation is `int`.

Important consequences:

* `Age` is **not interchangeable** with `int`
* You must **explicitly convert**:

  ```go
  var a Age = 10
  var x int = int(a) // conversion required
  ```

This prevents accidental misuse of semantically different values. ([Practical Go Lessons][1])

---

## The difference between named types and aliases

### Named type

```go
type MyInt int
```

→ a **new, distinct type**

### Type alias

```go
type MyInt = int
```

→ just another name for the same type

Named types can have methods; aliases cannot introduce new methods.

This distinction is crucial in API design.

---

## Struct types

A `struct` is a collection of fields:

```go
type User struct {
    ID   int
    Name string
}
```

Key facts:

* Each field has a **name and a type**
* Fields are accessed with:

  ```go
  u := User{ID: 1, Name: "Alice"}
  fmt.Println(u.Name) // "Alice"
  ```
* Structs are **value types**: assignment and passing to functions copies the data

---

## Zero values and types

Every type in Go has a **zero value** — a valid default.

Examples:

* `int` → `0`
* `bool` → `false`
* `string` → `""`
* pointer → `nil`
* slice → `nil`

This makes many types usable without explicit initialization.

---

## Type inference (`:=`) and explicit types

Within function bodies you commonly see:

```go
x := 42         // type inferred as int
y := "hello"    // type inferred as string
```

The compiler determines the type from the literal or expression.

---

## Struct zero values are useful

Uninitialized struct fields get their zero values:

```go
var u User       // ID: 0, Name: ""
```

This prevents undefined behavior and simplifies code.

---

## Composite type layout implication

Different composite types behave differently in memory:

* Arrays: contiguous, fixed size
* Slices: descriptor (pointer, length, capacity) + underlying array
* Maps: reference to runtime structure
* Channels: reference to runtime queue

Understanding these is important for performance and correctness.

---

## Why types matter in Go

Go’s type system helps you:

* avoid bugs through static checking
* document intent with distinct types
* control method sets via receiver type
* reason about memory and value semantics

A strong mental model of types is foundational for interfaces, methods, pointers, and generics later.

---

## Summary — what to remember

| Concept                 | Why it matters                                     |
| ----------------------- | -------------------------------------------------- |
| Named vs alias types    | Prevents accidental misuse via explicit conversion |
| Zero values             | Many types are immediately useful                  |
| Composite types         | Essential building blocks                          |
| Structs                 | Go’s core data aggregation                         |
| Pointer types           | Key to shared mutable state                        |
| Slice and map internals | Impact performance and behavior                    |

---

> Tip: When reading Go code, *always ask*: What is the underlying type?
> That determines how values behave and how they interact with functions and methods.

---


