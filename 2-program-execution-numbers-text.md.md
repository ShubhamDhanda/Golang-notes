
## Go Foundations — Practical Notes (Chapters 5–7)

> Based on practical-go-lessons.com  
> Focus: concepts that actually matter for Go development and revision  
> Skips generic math / CS facts unless they have Go-specific impact

---

## Chapter 5 — First Go Application

### The purpose of the first Go program

The first Go program is not about syntax — it introduces **how Go code is structured and executed**.

Minimal Go program:
```go
package main

import "fmt"

func main() {
    fmt.Println("Hello, world")
}
````

---

### `package main` and `main()` (IMPORTANT)

* `package main` is **special**
* A Go program becomes an **executable** only if:

  * it is in `package main`
  * it has a `func main()`

All other packages produce **libraries**, not executables.

Mental model:

* `package main` = entry point package
* `main()` = entry function

---

### Imports are explicit and required

```go
import "fmt"
```

* No implicit imports
* No unused imports allowed
* Compiler enforces cleanliness

This forces:

* clarity of dependencies
* removal of dead code
* predictable builds

---

### Go programs start from `main`, not top-to-bottom

Important:

* Code is **not executed top-down**
* Execution starts at `main()`
* Package initialization happens before `main()` (covered later)

This matters when reasoning about:

* side effects
* initialization
* program startup

---

### Build vs Run

```bash
go run main.go   // compile + execute (temporary)
go build         // compile → binary
```

Key difference:

* `go run` is for quick testing
* `go build` produces an artifact you can deploy

Real systems use `go build`, not `go run`.

---

## Chapter 6 — Binary and Decimal (Why Developers Must Care)

This chapter is **not about learning math**, but about **understanding how computers actually store data**.

---

### Everything is binary at the machine level

Computers store data using:

* bits (0 / 1)
* grouped into bytes
* interpreted by context

Numbers, text, pointers — everything is bits.

Why this matters:

* limits
* overflow
* precision
* memory layout
* performance

---

### Decimal vs Binary mismatch (IMPORTANT)

Humans think in base-10.
Computers operate in base-2.

This mismatch explains:

* floating-point precision issues
* unexpected rounding
* comparison bugs

Example:

```go
0.1 + 0.2 != 0.3
```

This is **not a Go bug** — it’s binary representation.

---

### Integers are exact, floats are approximations

Key rule:

* Integers (`int`, `int64`) → exact
* Floating-point (`float32`, `float64`) → approximate

Practical implication:

* Use integers for:

  * counters
  * IDs
  * money (with scaling)
* Use floats only when approximation is acceptable

---

### Bit size matters in Go

Go numeric types have **explicit sizes**:

```go
int8, int16, int32, int64
uint8, uint16, uint32, uint64
```

Why this matters:

* memory usage
* overflow behavior
* cross-platform consistency
* binary protocols

Do not assume `int` size — it is architecture-dependent.

---

## Chapter 7 — Hexadecimal, Octal, ASCII, UTF-8, Unicode, Runes

This chapter matters a LOT for:

* strings
* text processing
* bugs involving non-ASCII characters

---

### Hexadecimal (base-16) — why it exists

Hexadecimal is:

* a human-friendly view of binary
* compact and readable
* commonly used in:

  * memory dumps
  * binary formats
  * debugging

In Go:

```go
0xFF   // hexadecimal literal
```

Hex maps cleanly to bytes (2 hex digits = 1 byte).

---

### Octal (rare but relevant)

Octal is mostly used for:

* Unix file permissions

In Go:

```go
0o755
```

This matters when working with:

* file systems
* permissions
* system-level code

---

### ASCII vs Unicode (CRITICAL)

ASCII:

* 7-bit
* English-only
* limited

Unicode:

* global character set
* includes all languages and symbols
* assigns **code points**

Go uses **Unicode everywhere**.

---

### UTF-8 (Go’s string encoding)

Go strings are:

* sequences of bytes
* encoded as UTF-8 by convention

Important:

* UTF-8 is variable-length
* one character ≠ one byte

Example:

```go
len("é")    // 2 bytes
len("你")   // 3 bytes
```

This breaks naive assumptions.

---

### `byte` vs `rune` (VERY IMPORTANT)

In Go:

```go
type byte = uint8   // raw byte
type rune = int32   // Unicode code point
```

* `byte` → storage
* `rune` → character

Example:

```go
for _, r := range "你好" {
    fmt.Println(r)
}
```

You iterate over **runes**, not bytes.

---

### Why this matters in real code

Common bugs:

* counting characters using `len(string)`
* slicing strings at byte boundaries
* assuming ASCII-only input

Correct mental model:

* `string` = bytes
* `rune` = character
* indexing a string gives a byte, not a rune

---

## Key Takeaways (Revision-Focused)

* Go executables require `package main` + `main()`
* Go enforces explicit imports and clean dependencies
* Integers are exact; floats are approximations
* Binary representation explains many “weird” bugs
* Go strings are UTF-8 encoded byte sequences
* `len(string)` counts bytes, not characters
* Use `rune` when dealing with human text

---

## Note to Future Me

If something feels broken or surprising:

* check numeric types
* check encoding assumptions
* check byte vs rune usage

Most bugs here are **mental model bugs**, not language bugs.

```

---
