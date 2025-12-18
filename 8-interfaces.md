# Go Interfaces — Practical Revision Notes

> Based on Chapter 16 of Practical Go Lessons (interfaces are a core Go concept)  
> Focused on how interfaces *actually work* in Go, when they’re useful, and common gotchas

---

## What an Interface *Is* in Go

An **interface** in Go is a **type** that defines a **set of method signatures** without specifying how they are implemented.  
It describes *behavior*, not data structure. :contentReference[oaicite:0]{index=0}

Important distinction:
- An interface **defines what methods something must have**
- It does **not define how that behavior is done**

Example:
```go
type Printer interface {
    Print()
}
````

Any type that has a `Print()` method satisfies this interface.

---

## Implicit Implementation (No `implements` Keyword)

Go interfaces are implemented **implicitly**:

* You do *not* declare that a type implements an interface.
* A type implements an interface simply by having its methods. ([GeeksforGeeks][1])

Example:

```go
type User struct {}
func (u User) Print() {}
```

Here:

* `User` has a method `Print()`
* Therefore `User` implements `Printer` automatically

This reduces boilerplate and coupling.

🧠 **Mental model:**

> If a type has all the methods an interface demands, Go treats it as an implementation.

---

## Interfaces Are Types

You can declare variables of an interface type:

```go
var p Printer
```

This `p` can hold **any value whose type implements `Printer`**.

This enables **polymorphism** without inheritance.

---

## Dynamic Nature of Interface Values

An interface value internally stores **two things**:

1. The **concrete type**
2. The **concrete value**

This leads to an important rule:

```go
var p Printer = (*User)(nil)
fmt.Println(p == nil) // false
```

Why?

* Type is non-nil (`*User`)
* Value is nil
  So the interface value is **not nil**.
  This subtlety is a famous gotcha in Go. ([GeeksforGeeks][1])

**Rule:**

> An interface is nil **only when both the type and value are nil**.

---

## Using Interfaces in Functions

Interfaces enable flexible APIs:

```go
func PrintAll(p Printer) {
    p.Print()
}
```

Call with any implementing type:

```go
PrintAll(User{})
```

This is the foundation of flexible design in Go.

---

## Type Assertion — Getting Back the Concrete Type

When you have an interface, you can assert what concrete type it holds:

```go
value, ok := i.(User)
```

* `ok` is true if the type matches
* otherwise false with no panic

Useful for extracting specific behavior from an interface value.

---

## Type Switch — Handling Multiple Possibilities

You can branch based on the **dynamic type** in an interface:

```go
switch v := i.(type) {
case User:
    // handle User
case *User:
    // handle *User
default:
    // fallback
}
```

This is common in code dealing with many kinds of values.

---

## The `empty interface` (`interface{}`)

The *empty interface* has **zero methods**:

```go
var x interface{}
```

Because **all types implement zero methods**, the empty interface can hold **any value**.

Useful when you need a generic container or are accepting arbitrary arguments.

Example:

```go
func log(v interface{}) {}
```

But beware:

* you lose static type guarantees
* you need type assertions to retrieve the original type

---

## Why Interfaces Matter in Go

### 1. Decoupling behavior from implementation

Interfaces allow you to write functions that depend on *what something does*, not *what it is*.

Example:

* `Reader` in Go standard library abstracts *reading* from many sources.

This leads to:

* modular code
* easier testing
* easier mocking

---

### 2. Flexible APIs

You can define APIs that accept interfaces:

```go
func Process(r io.Reader) {}
```

Now `Process` works with:

* file readers
* network readers
* byte buffers
  …without changing `Process` itself.

---

### 3. Testability

Interfaces make testing easy by allowing mocks:

```go
type DB interface {
    Query(string) Result
}
```

In tests:

```go
var mockMock DB = fakeDB{}
Process(mockDB)
```

---

## Summary — Key Takeaways

| Concept                      | What it means                              |
| ---------------------------- | ------------------------------------------ |
| Interface                    | A contract of methods (behavior)           |
| Implicit implementation      | Go automatically recognizes implementation |
| Interface value              | Contains type + value                      |
| `interface{}`                | Can hold *any* type                        |
| Type assertion & type switch | Tools to extract concrete type             |

---

## Revision Checklist

* 🧠 Interfaces define *behavior, not structure*
* 💡 Any type satisfies an interface by having its methods
* 📌 Interface values are `(type, value)` under the hood
* 🔑 Empty interface can hold anything
* 🤝 Interfaces are key to flexible, testable Go code

