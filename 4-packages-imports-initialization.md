# Packages, Imports, and Initialization in Go

> Based on Practical Go Lessons (Chapters 11 & 12)  
> Focused on Go-specific rules, guarantees, and real-world implications  
> Skips generic module / namespace explanations

---

## Packages in Go — What Actually Matters

### What a package really is (Go-specific view)

In Go:
- A **package** is a directory of `.go` files
- All files in the directory:
  - belong to the same package
  - are compiled together
  - share visibility of unexported identifiers

Files are just a **physical split**, not a logical boundary.

This means:
- there is no “file-level private”
- privacy is at **package level only**

---

### Package name vs import path (CRITICAL)

Two different concepts:

- **Import path** → identity + location  
  ```go
  import "github.com/user/project/foo"


* **Package name** → how it’s referenced in code

  ```go
  foo.Bar()
  ```

Important rule:

> **Uniqueness is enforced on import paths, not package names**

Many packages can be named `foo`, `util`, `config`, etc.

---

### Why short package names are idiomatic

Go code is read like:

```go
http.ListenAndServe()
json.Marshal()
fmt.Println()
```

Rule of thumb:

> Package names should read well at the call site

Avoid:

```go
verylongpackagename.DoSomething()
```

---

### Export rules (simple but strict)

* **Capitalized** identifiers → exported
* **lowercase** identifiers → package-private

```go
type User struct {}   // exported
type user struct {}   // private
```

There are:

* no access modifiers
* no friend classes
* no protected scope

This keeps visibility rules simple and predictable.

---

### One package, many files (design implication)

Because all files in a package share scope:

* splitting files is about **organization**, not encapsulation
* you can group code by concern

Common pattern:

```text
user.go
user_validation.go
user_storage.go
```

All belong to the same package and see each other’s internals.

---

## Imports — Rules That Matter

### Imports are explicit and enforced

```go
import "fmt"
```

Go enforces:

* no unused imports
* no implicit imports
* no circular imports

This guarantees:

* clean dependency graphs
* predictable builds
* fast compilation

---

### Import aliases

Used to:

* avoid name conflicts
* improve readability

```go
import stdjson "encoding/json"
```

Very common in real codebases.

---

### Blank (`_`) imports (IMPORTANT)

```go
import _ "github.com/lib/pq"
```

Meaning:

* import the package
* execute its `init()`
* do not bind it to a name

Used for:

* driver registration
* plugin systems
* feature enablement

If removing an import:

* does not break compilation
* but breaks runtime behavior

…it is almost certainly a blank import.

---

### Dot imports (generally avoid)

```go
import . "fmt"
```

Effects:

* brings identifiers directly into scope
* pollutes namespace
* harms readability

Acceptable only in:

* tests
* very small scopes

---

### Circular imports are forbidden (by design)

Go **does not allow**:

```text
A → B → A
```

Reason:

* package initialization order becomes ambiguous
* dependency direction must be clear

If you hit this:

* extract interfaces
* move shared types to a smaller package
* rethink dependency direction

Circular imports are a **design smell**, not a limitation.

---

## Package Initialization — The Real Model

### Big picture

Before `main()` runs:

* Go initializes **all packages exactly once**
* in a **well-defined order**

Understanding this avoids subtle bugs.

---

## Initialization Order (MOST IMPORTANT)

### Across packages

Initialization follows the dependency graph:

```text
main → A → B → C
```

Order of execution:

```text
C → B → A → main
```

Imported packages initialize **before** the importer.

---

### Inside a single package

Order is:

1. Package-level variable initialization
2. `init()` functions
3. `main()` (only for `package main`)

File order does **not** define execution order.

---

## Package-Level Variables

### What they are

Any variable declared outside a function:

```go
var config Config
```

Important rule:

> There is **exactly one instance** of a package per program

That instance is shared across:

* all files
* all imports
* all goroutines

---

### Why this is dangerous

Package-level mutable state:

* leaks across tests
* causes order-dependent failures
* creates hidden coupling

Common test bug:

```go
TestA modifies global
TestB breaks unexpectedly
```

---

### When package variables are OK

Acceptable uses:

* constants
* immutable configuration
* loggers
* registries
* sync primitives

Avoid:

* mutable global state
* runtime configuration changes

---

## `init()` — What It Is (and Isn’t)

### What `init()` does

* runs automatically
* runs once per package
* runs after variables
* cannot be called manually
* can exist multiple times (across files)

```go
func init() {
    register()
}
```

---

### Valid uses of `init()`

Good use cases:

* registration (drivers, plugins)
* sanity checks
* default setup

Example:

```go
func init() {
    sql.Register("postgres", driver)
}
```

---

### What NOT to do in `init()`

Avoid:

* business logic
* network calls
* starting goroutines
* heavy computation
* reading user input

Reason:

* hidden side effects
* hard to test
* hard to reason about startup

---

### `init()` failure behavior

If `init()` panics:

* program exits
* `main()` never runs

This makes `init()` failures harder to diagnose.

---

## Blank Imports + init() = Plugin Pattern

Common Go pattern:

```go
import _ "myapp/internal/plugins/postgres"
```

Each plugin:

* registers itself via `init()`
* exposes no direct API
* activates only when imported

This pattern is used heavily in:

* `database/sql`
* `image`
* `net/http`

---

## `package main` and Program Startup

A Go program becomes executable only if:

* package name is `main`
* it defines `func main()`

All other packages are libraries.

Execution starts at:

```go
main.main()
```

…but only **after all package initialization is complete**.

---

## Key Mental Models (Revision-Focused)

* Import paths define identity
* Package names define readability
* Packages initialize once, globally
* Initialization follows dependency order
* `init()` is for registration, not logic
* Package-level state is shared state
* Circular imports indicate bad design

---

## Note to Future Me

If something behaves strangely at startup:

* check `init()` usage
* check package-level variables
* check import order
* check blank imports

Most “mysterious” startup bugs are initialization bugs.

---
