
# Pointers in Go — Practical Revision Notes

> Based on Practical Go Lessons — Chapter 15  
> Focus: Go’s pointer semantics, value vs reference behavior, and real-world usage

---

## What a Pointer Means in Go (Practical View)

A pointer in Go:
- holds the **address of a value**
- allows indirect access to that value
- enables shared, mutable state

Pointer type syntax:
```go
*T   // pointer to type T
````

Example:

```go
var x int = 10
var p *int = &x
```

Here:

* `x` is the value
* `&x` is the address
* `p` points to `x`

---

## Dereferencing (`*`) — Reading and Writing

Dereferencing a pointer means accessing the value it points to:

```go
fmt.Println(*p) // read value
*p = 20         // write value
```

After this:

```go
x == 20
```

Key rule:

> Writing through a pointer modifies the original value.

---

## Value Semantics vs Pointer Semantics (CRITICAL)

### Passing by value (default in Go)

```go
func inc(x int) {
    x++
}
```

Calling:

```go
a := 10
inc(a)
```

Result:

```go
a == 10 // unchanged
```

Because:

* `x` is a copy
* changes do not escape the function

---

### Passing by pointer

```go
func inc(x *int) {
    (*x)++
}
```

Calling:

```go
a := 10
inc(&a)
```

Result:

```go
a == 11
```

Because:

* the function modifies the original value via pointer

---

## Pointers Enable Mutation Across Function Boundaries

This is the **main reason pointers exist** in Go.

Use pointers when:

* a function must modify its argument
* copying would be expensive
* shared state is intentional

Do **not** use pointers by default — only when needed.

---

## Structs and Pointers (Very Common)

Structs are value types.

```go
type User struct {
    Name string
}
```

Passing by value copies the struct:

```go
func rename(u User) {
    u.Name = "Bob"
}
```

Original unchanged.

Passing by pointer:

```go
func rename(u *User) {
    u.Name = "Bob"
}
```

Original modified.

This pattern is extremely common in Go.

---

## Go Automatically Dereferences Struct Pointers

This is Go-specific convenience.

Given:

```go
u := &User{Name: "Alice"}
```

You can write:

```go
u.Name = "Bob"
```

Instead of:

```go
(*u).Name = "Bob"
```

Rule:

> Go automatically dereferences pointers when accessing struct fields.

This applies to:

* field access
* method calls

---

## Zero Value of a Pointer

The zero value of any pointer type is:

```go
nil
```

Example:

```go
var p *int
```

At this point:

* `p == nil`
* dereferencing it will panic

```go
fmt.Println(*p) // panic
```

Always check for `nil` when a pointer may not be initialized.

---

## Pointers Are Not References (Important Distinction)

In Go:

* pointers are explicit
* they are values themselves
* you can reassign them

```go
p1 := &x
p2 := p1
```

Now:

* `p1` and `p2` point to the same value
* but they are separate pointer variables

This explicitness avoids hidden aliasing.

---

## No Pointer Arithmetic

Go **does not allow pointer arithmetic**:

```go
p++ // ❌ illegal
```

This:

* prevents memory corruption
* improves safety
* simplifies reasoning

Go trades low-level control for correctness.

---

## Pointers and Methods (Recap Link)

When a method has a pointer receiver:

```go
func (u *User) Rename(name string) {
    u.Name = name
}
```

You can still call it on a value:

```go
u := User{}
u.Rename("Bob")
```

Go rewrites this as:

```go
(&u).Rename("Bob")
```

As long as the value is addressable.

---

## Pointers and Interfaces (Subtle but Important)

If a method has a pointer receiver:

* only `*T` has that method
* `T` does not

This affects interface satisfaction.

```go
type Renamer interface {
    Rename(string)
}
```

If:

```go
func (u *User) Rename(string) {}
```

Then:

```go
var r Renamer

r = &User{} // ✅
r = User{}  // ❌
```

This is not about pointers — it’s about **method sets**.

---

## When to Use Pointers (Rules of Thumb)

Use pointers when:

* you need to modify the value
* copying the value is expensive
* the value represents shared state
* nil is a meaningful state

Avoid pointers when:

* values are small
* immutability is desired
* clarity is more important than performance

---

## Common Beginner Mistakes

❌ Using pointers everywhere “for performance”
❌ Dereferencing nil pointers
❌ Confusing pointer semantics with reference semantics
❌ Forgetting pointer receivers affect interface implementation

---

## Mental Models to Remember

* Go always passes arguments **by value**
* A pointer is just a value that holds an address
* Mutability requires pointers
* Struct field access auto-dereferences pointers
* Pointer receivers affect method sets
* No pointer arithmetic = safer code

---

## Note to Future Me

If behavior is confusing:

* check whether a value or pointer is being passed
* check whether a method has a pointer receiver
* check for unintended copies
* check for `nil` pointers

Most pointer bugs are **mental model bugs**, not language bugs.
