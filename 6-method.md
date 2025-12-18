
# Go Methods — Practical Revision Notes

> Based on Practical Go Lessons — Chapter 14  
> Focus: How methods work in Go, how they relate to types, pointers, values, and interfaces

---

## What a Go Method Really Is

In Go, a **method** is just a **function with a receiver**.

Example:
```go
func (u User) Print() {
    fmt.Println(u.Name)
}
````

Under the hood this is equivalent to:

```go
func Print(u User) {
    fmt.Println(u.Name)
}
```

The only difference is that:

* the method is **attached to the type**
* you can call it as:

  ```go
  u.Print()
  ```

This is *syntax sugar* for calling a function with the receiver as the first argument.

---

## Why Methods Exist

Methods group behavior with a specific type.

Instead of:

```go
PrintUser(u)
```

We write:

```go
u.Print()
```

This:

* improves readability
* makes method sets concretely available to interfaces
* encourages behavior to live with the data it operates on

---

## Receivers — Value vs Pointer

### Value receiver

```go
func (u User) Rename(newName string) {
    u.Name = newName
}
```

Here:

* `u` is a **copy** of the value
* changes made inside the method do **not** affect the original

```go
u := User{Name: "Alice"}
u.Rename("Bob")
fmt.Println(u.Name) // still "Alice"
```

---

### Pointer receiver

```go
func (u *User) Rename(newName string) {
    u.Name = newName
}
```

Here:

* `u` is a **pointer**
* modifications affect the original value

```go
u := User{Name: "Alice"}
u.Rename("Bob")
fmt.Println(u.Name) // now "Bob"
```

---

## Go Automatically Takes Addresses

You might be surprised this works:

```go
u := User{Name: "Alice"}
u.Rename("Bob")
```

Even though `Rename` has a pointer receiver, Go implicitly rewrites:

```go
(&u).Rename("Bob")
```

This convenience:

* makes code cleaner
* avoids explicit `&` in common cases

But **only if the value is addressable**.

---

## When Go Cannot Take the Address

Calling methods with pointer receivers on rvalues (temporary values) is not allowed:

```go
User{Name: "Alice"}.Rename("Bob") // ❌ cannot take address
```

There is no stable memory for Go to take the address of.

---

## Method Sets — A Core Concept

Each type in Go has a **method set** — the set of methods you can call on values of that type.

Given:

```go
func (u User) A() {}
func (u *User) B() {}
```

Then:

* `User` has method set: `A()`
* `*User` has method set: `A(), B()`

This impacts:

* which methods are available
* which interfaces a type satisfies

---

## Methods and Interfaces — How They Connect

Interfaces are defined by **methods**:

```go
type Stringer interface {
    String() string
}
```

If a type has the required methods, it **implicitly** implements the interface.

No `implements` keyword needed.

Example:

```go
func (u User) String() string {
    return u.Name
}
```

Then:

```go
var s Stringer = User{"Alice"} // works
```

The value satisfies `Stringer` because:

* it has the right methods
* the method set matches

---

## Pointer Receivers and Interfaces

If a method has a pointer receiver:

```go
func (u *User) Greet() {}
```

Then:

* `*User` has `Greet()` → works with interface
* `User` **does not** → cannot satisfy interface by value

Example:

```go
var g Greeter

g = &User{} // ✅
g = User{}  // ❌ does not satisfy Greeter
```

This rule is a direct result of method sets.

---

## Why Go Binds Methods to Types, Not Values

Methods belong to **types**, not to values.

This means:

* you can group behavior with a type
* behavior travels with the type
* interfaces can depend on behavior without knowing concrete types

---

## Rules about Where Methods Can Be Defined

You may only define a method:

* in the **same package** as the type
* on a **named type**

Examples:

```go
type MyInt int // allowed
func (m MyInt) Foo() {} // method allowed
```

Not allowed:

```go
func (i int) Foo() {} // ❌ cannot add method to built-in
```

This prevents:

* adding methods to unrelated types
* modifying other packages’ behavior unexpectedly

---

## Common Patterns

### Mutating receivers

Use pointer receivers when:

* the method modifies the receiver
* the receiver is large (copy cost)
* you want consistent behavior

### Value receivers

Use value receivers when:

* the method does not mutate state
* the type is small or immutable

Both styles are idiomatic depending on intent.

---

## Summary — What to Remember

* Methods are **functions with receivers**
* Value vs pointer receiver determines **mutability**
* Go automatically takes addresses for pointer receiver calls when possible
* Method sets determine **interface satisfaction**
* You cannot define methods on built-in types
* Interfaces are satisfied **implicitly**

Methods + types + interfaces = Go’s core abstraction mechanism.

---

## Revision Pointers

* When reading Go, *always ask*:
  **Is this a value or pointer receiver? What methods are in its method set?**
* Especially when working with interfaces:

  * pointer receivers can *exclude* values from satisfying an interface
  * value receivers are usually more permissive

