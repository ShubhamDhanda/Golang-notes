
# Arrays, Slices, and Maps in Go — Practical Revision Notes

> Based on Practical Go Lessons — Chapters 20, 21, 22  
> Focus: Go-specific behavior, semantics, and pitfalls  
> These three belong together — understanding them together prevents bugs

---

## Big Picture Mental Model

In Go:
- **arrays** are values
- **slices** are descriptors (references)
- **maps** are reference types

They look similar syntactically, but behave **very differently**.

Understanding *which ones copy data and which ones share data* is critical.

---

## Arrays — Fixed Size, Value Semantics

### What matters about arrays in Go

```go
var a [3]int
````

Key properties:

* fixed size (part of the type)
* value type
* copied on assignment and function calls

```go
b := a
b[0] = 10
```

Here:

* `a` is unchanged
* `b` is a full copy

---

### Arrays are rarely used directly

Arrays exist mainly:

* as backing storage for slices
* for low-level or fixed-size data

In real Go code:

* you almost always use **slices**
* arrays show up mostly in APIs or internals

---

### Arrays as function parameters

```go
func f(a [3]int) {}
```

Calling `f(arr)` copies the entire array.

To avoid copying:

```go
func f(a *[3]int) {}
```

---

## Slices — Dynamic Views Over Arrays (MOST IMPORTANT)

### What a slice actually is

A slice is **not an array**.

A slice is a small struct containing:

* pointer to an array
* length
* capacity

```go
[]T  // slice of T
```

This is why slices behave like references.

---

### Slice creation

```go
s := []int{1, 2, 3}
```

or

```go
s := make([]int, 3, 5)
```

Important:

* `len` → usable elements
* `cap` → underlying array size

---

### Slices are passed by value, but reference data

This is subtle but critical.

```go
func modify(s []int) {
    s[0] = 99
}
```

Calling:

```go
a := []int{1, 2, 3}
modify(a)
```

Result:

```go
a[0] == 99
```

Why?

* slice header is copied
* underlying array is shared

---

### Appending to slices

```go
s = append(s, 4)
```

Important behavior:

* if capacity allows → same underlying array
* if capacity exceeded → **new array allocated**

This means:

* appending may or may not affect other slices sharing the array

This is a **common source of bugs**.

---

### Slice aliasing pitfall

```go
a := []int{1, 2, 3}
b := a[:2]

b = append(b, 9)
```

Depending on capacity:

* `a` might change
* or `b` might get a new array

Never assume append is isolated unless you control capacity.

---

### Slicing creates shared views

```go
b := a[1:3]
```

Now:

* `a` and `b` share the same array
* changes in one may affect the other

---

### Copying slices explicitly

Use `copy` when you want isolation:

```go
dst := make([]int, len(src))
copy(dst, src)
```

This creates a **true independent copy**.

---

## Maps — Reference Types With Runtime Backing

### What matters about maps in Go

```go
m := map[string]int{}
```

Maps are:

* reference types
* backed by a runtime hash table
* not safe for concurrent writes

---

### Map zero value

```go
var m map[string]int
```

* `m == nil`
* reads are safe
* writes panic

You must initialize before writing:

```go
m = make(map[string]int)
```

---

### Map assignment and function calls

Maps behave like references:

```go
func f(m map[string]int) {
    m["a"] = 1
}
```

Calling:

```go
f(myMap)
```

Modifies the original map.

There is **no copying** of map contents.

---

### Checking key existence

```go
v, ok := m["key"]
```

* `ok == false` → key not present
* `v` is zero value of the value type

This is the idiomatic pattern.

---

### Iteration order is random

```go
for k, v := range m {}
```

Important:

* iteration order is deliberately randomized
* never rely on map ordering

If you need ordering:

* extract keys
* sort separately

---

### Maps are not safe for concurrent writes

Concurrent writes cause a runtime panic.

Safe patterns:

* use `sync.Mutex`
* use `sync.Map`
* confine map usage to one goroutine

---

## Arrays vs Slices vs Maps — Side-by-Side

| Feature           | Array | Slice            | Map         |
| ----------------- | ----- | ---------------- | ----------- |
| Size              | Fixed | Dynamic          | Dynamic     |
| Value / Reference | Value | Descriptor (ref) | Reference   |
| Copied on assign  | Yes   | Header only      | No          |
| Backed by runtime | No    | Yes              | Yes         |
| Common use        | Rare  | Very common      | Very common |

---

## Common Mistakes to Remember

❌ Assuming slices are deep-copied
❌ Forgetting append can reallocate
❌ Writing to nil maps
❌ Relying on map iteration order
❌ Using arrays when slices are intended

---

## Practical Rules of Thumb

* Use **arrays** only when size is part of the type
* Use **slices** for ordered collections
* Use **maps** for key–value access
* Use `copy` when you need isolation
* Be explicit about ownership when sharing slices

---

## Mental Models to Lock In

* Arrays copy data
* Slices share data unless copied
* Append may reallocate
* Maps are pointers with runtime backing
* Nil maps read fine, write panic
* Map order is never guaranteed

---

## Note to Future Me

If a bug involves:

* unexpected mutation → check slice sharing
* missing data → check map initialization
* weird ordering → check map iteration
* performance issues → check slice capacity and copying

Most collection bugs in Go come from **wrong assumptions**, not syntax.

