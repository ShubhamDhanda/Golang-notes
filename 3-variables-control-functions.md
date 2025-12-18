# Variables, Control Flow, and Functions in Go

> Notes based on Chapters 8–10 of Practical Go Lessons  
> Focused on Go-specific behaviors, idioms, and pitfalls  
> General programming concepts are mentioned only when needed to understand Go

---

## Variables, Constants, and Basic Types

### `var` declarations

Go uses explicit `var` declarations:

```go
var x int
````

This:

* declares a variable
* initializes it to the **zero value** of its type
* must be used (no unused variables)

Zero values:

```go
var i int     // 0
var s string  // ""
var f float64 // 0.0
var b bool    // false
```

**Important Go rule:**

> Variables are usable immediately (zero value) — no null before init.

---

### Short declaration (`:=`)

Inside functions, you can use:

```go
x := 10
```

This:

* infers the type
* is shorthand for `var x = 10`

Limitations:

* **only inside functions**
* cannot be used at package level

---

### Types matter (again)

Go is **statically typed**: types are checked at compile time.

Example:

```go
var a int = 10
var b float64 = 10.0
// a = b // ❌ compile error
```

Must convert explicitly:

```go
a = int(b)
```

This avoids accidental mixing of incompatible types.

---

### Constants (`const`)

Constants are:

* unchangeable
* often typed but can be untyped

Untyped constants allow:

* flexible use in expressions
* better precision

Example:

```go
const Pi = 3.14159
```

Constants are evaluated at compile time when possible.

---

### Numeric types quick review

Go has fixed-width types:

```text
int8, int16, int32, int64
uint8, uint16, uint32, uint64
float32, float64
```

Important:

* `int` and `uint` are **machine-dependent** (32 or 64 bit)
* use specific sizes for binary protocols and explicit behavior

---

### Boolean

Go uses `bool` with only two values:

```go
true
false
```

There are **no truthy / falsy** values like in some languages.

---

### String

Strings are:

* **immutable**
* sequences of bytes
* UTF-8 encoded by convention

Indexing a string yields a **byte**:

```go
s := "abc"
b := s[0] // byte (97)
```

Multi-byte characters require `rune` to interpret as Unicode code points.

---

### Rune (`rune`)

```go
type rune = int32
```

A `rune` represents a Unicode code point:

```go
for _, r := range "你好" {
    fmt.Println(r)
}
```

Each `r` is a rune, not a byte.

---

## Control Statements

Control flow in Go uses familiar constructs:

* `if`
* `else`
* `switch`
* `for`
* `break`, `continue`

But the Go versions have some **key differences** worth remembering.

---

### `if` with short statement

Go allows you to initialize variables in the `if` head:

```go
if err := f(); err != nil {
    // handle error
}
```

This limits the scope of `err` to the `if` block — tidy and idiomatic.

---

### No ternary operator

Go does **not** have `?:`:

```go
// not allowed in Go
x := condition ? a : b
```

Use a regular `if` instead — explicit and clear.

---

### Go `switch`

Go’s `switch` is more powerful than typical C-like switches:

* Cases don’t fall through by default
* `switch` can be used without an expression

Example:

```go
switch {
case x < 0:
case x == 0:
default:
}
```

To force fallthrough:

```go
case 1:
    fallthrough
```

---

### `for` is the only loop

There is **no `while` or `do-while`** — use `for` for everything:

```go
for i := 0; i < n; i++ {}
for ; condition; {} // while
for {}              // infinite
```

This reduces branch points and improves readability.

---

### `break`, `continue`, `return`

Works as expected.
Important nuance:

* `break` exits the innermost loop or `select`
* you can label loops for explicit control

```go
Outer:
for i := 0; i < 10; i++ {
    for j := 0; j < 10; j++ {
        break Outer
    }
}
```

---

## Functions

### Declaration

```go
func add(a, b int) int {
    return a + b
}
```

Go functions:

* are first class
* can return multiple values
* can take multiple parameters

---

### Multiple return values (Go signature)

Go commonly uses multiple return values for ordinary conditions, not just errors:

```go
func divmod(a, b int) (int, int) {
    return a / b, a % b
}
```

Common pattern:

```go
q, r := divmod(10, 3)
```

---

### Named return values

Functions can name their return variables:

```go
func split(sum int) (x, y int) {
    x = sum / 2
    y = sum - x
    return // implicit return of x, y
}
```

Use sparingly — they make sense when the names add meaning.

---

### Defer

`defer` schedules a function to run **when the surrounding function returns**:

```go
defer file.Close()
```

Important properties:

* executes even on panic
* executes in **LIFO order**
* useful for cleanup

---

### Variadic functions

Functions can take a variable number of arguments:

```go
func sum(vals ...int) int {}
```

You can pass a slice with `...`:

```go
sum(nums...)
```

---

### First-class functions

Functions can be:

* assigned to variables
* passed as parameters
* returned from other functions

```go
f := func(x int) int { return x * 2 }
```

This opens up functional patterns, callbacks, and abstractions.

---

## Go-Specific Function and Control Nuances

### No implicit conversions

Go does not do automatic type conversion:

```go
var i int = 10
var f float64 = 10.0

// i = f // ❌ compile error
// must convert explicitly
i = int(f)
```

This avoids subtle bugs, especially in numeric code.

---

### No exceptions, only errors

Go has no exception mechanism.
Error handling is **explicit return values**:

```go
result, err := doSomething()
if err != nil {
    // handle
}
```

This “no magic” approach improves clarity and testability.

---

### Explicit scope and shadowing

Variables declared in `if`, `for`, etc. are scoped to that block.

Example:

```go
if x := f(); x > 0 {
    // x exists here
}
// x is gone here
```

This helps limit side effects and avoid unintended reuse.

---

## Key Go Idioms to Remember

### Short declarations (`:=`) inside functions

Use for concise local variable creation.

### Multiple return values

Used extremely often (especially with errors).

### `if` with initialization

Helps limit scope neatly.

### `defer` for cleanup

Always use for paired actions (open/close, lock/unlock).

### No implicit conversions

Always convert types explicitly.

### `for` is the only loop

There are no other loop constructs.

---

## Practical Examples (keep for revision)

### Swap using multiple return values

```go
a, b = b, a
```

God-like simplicity.

---

### Error handling pattern

```go
if err := do(); err != nil {
    // handle
}
```

Idiomatic and ubiquitous.

---

### Defer cleanup

```go
f, _ := os.Open(file)
defer f.Close()
```

Ensures proper resource management.

---

## Final Mental Models (Big Picture)

### Functions in Go

* are composable
* return multiple values deliberately
* do not throw exceptions

### Control flow in Go

* is explicit
* is always readable
* avoids hidden side effects

### Variable handling

* strong typing prevents surprises
* short declarations keep code concise

---
