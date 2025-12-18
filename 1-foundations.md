# Go Foundations — Practical Notes (Chapters 1–4)

> Personal notes based on https://www.practical-go-lessons.com  
>  
> Goal:  
> - Not a tutorial  
> - Not a cheat sheet  
> - But a **mental-model refresher** I can reread months later and still *understand* Go’s foundations

---

## Chapter 1 — Programming a Computer

### What programming actually means

Programming is the act of converting **human intent** into **precise, unambiguous instructions** that a computer can execute.

Important realities:
- Computers do exactly what they are told
- They do not infer intent
- They do not guess
- They do not correct mistakes

If a program behaves incorrectly, the computer is almost never “wrong”.
The instructions were incomplete, ambiguous, or incorrect.

This idea becomes crucial later when:
- debugging
- writing tests
- reasoning about concurrency
- dealing with production bugs

---

### Determinism is the baseline expectation

A program is expected to be deterministic:

> Same input + same code + same environment ⇒ same output

If this is not true, something external is influencing the result:
- time
- randomness
- shared state
- environment variables
- filesystem
- network

Go is designed to favor **predictable, deterministic programs**.

---

### Input → Processing → Output (universal model)

Every program can be reduced to:

1. **Input**
   - user input
   - files
   - network requests
   - flags / arguments

2. **Processing**
   - computation
   - transformation
   - decision making

3. **Output**
   - terminal
   - file
   - network response

This model applies equally to:
- CLI tools
- HTTP servers
- background workers
- distributed systems

If code feels confusing, identify these three parts.

---

## Chapter 2 — The Go Language

### What Go is designed for

Go is designed for:
- simplicity
- correctness
- readability
- maintainability
- large codebases with many developers

Go is intentionally **not** designed to:
- be clever
- support heavy abstraction
- hide behavior
- optimize for minimal keystrokes

---

### Simplicity is intentional, not a limitation

Go avoids:
- inheritance hierarchies
- operator overloading
- implicit conversions
- metaprogramming tricks

Why?
- These features make code harder to reason about
- They scale poorly in teams
- They hide behavior

Go trades:
- short-term convenience  
for
- long-term clarity

---

### Readability over writability

Go code is optimized to be:
- read
- reviewed
- maintained

Not just written.

This is why:
- formatting is enforced (`gofmt`)
- there is usually one obvious way to do things
- verbosity is sometimes intentional

You write code once, but you read it many times.

---

### Go is opinionated by design

Go enforces:
- formatting
- error handling style
- visibility rules
- package conventions

This reduces:
- bikeshedding
- personal style conflicts
- cognitive load

The language nudges teams toward consistency.

---

## Chapter 3 — The Terminal

### Why the terminal matters in Go

The terminal is not optional in Go development.

You will use it to:
- build programs
- run code
- execute tests
- manage dependencies
- debug failures
- run CI/CD pipelines

IDEs are helpers — the terminal is the foundation.

---

### Understanding commands

When you type:
```bash
go build
````

You are:

* executing a program called `go`
* passing `build` as an argument

This same model applies to:

```bash
ls
git status
docker run
```

Everything is:

> program + arguments + environment

---

### Filesystem awareness is critical

You must understand:

* current working directory
* relative paths (`./`, `../`)
* absolute paths (`/home/user/...`)
* difference between files and directories

Many Go errors come from:

* running commands in the wrong directory
* misunderstanding paths

---

### Exit codes and automation

Programs return exit codes:

* `0` → success
* non-zero → failure

This is how:

* shell scripts detect errors
* CI pipelines fail builds
* tools compose together

Go tooling relies heavily on exit codes.

---

## Chapter 4 — Setting Up the Development Environment

### What “setup” really means

Setting up Go is about:

* predictability
* reproducibility
* minimal moving parts

Not about:

* heavy IDE configuration
* complex frameworks
* boilerplate generators

Go intentionally keeps setup simple.

---

### Go installation sanity check

After installation, this must work:

```bash
go version
```

If it doesn’t:

* Go is not installed correctly
* or PATH is misconfigured

Nothing else matters until this works.

---

### Go Modules (important context)

Modern Go uses **Go Modules**:

* dependencies are explicit
* versions are tracked
* projects can live anywhere

You do not need deep module knowledge yet, but remember:

* GOPATH is no longer central
* module-based development is the default

---

### Editor choice

Any editor works:

* VS Code
* GoLand
* Vim
* Emacs

What matters more than the editor:

* understanding compiler errors
* reading Go code
* using the terminal

Tooling does not replace understanding.

---

### Go toolchain basics

Important commands to recognize early:

```bash
go run    // compile + execute
go build  // compile binary
go test   // run tests
go fmt    // format code
```

Go treats tooling as part of the language, not an afterthought.

---

## How These Chapters Fit Together

These chapters do not teach Go syntax.

They teach:

* how to think about programs
* how Go expects you to work
* why Go feels strict and explicit

They prepare you for:

* static typing
* explicit error handling
* packages and imports
* methods and interfaces
* concurrency later

If these foundations are weak:

* Go feels annoying and rigid

If they are strong:

* Go feels clean, predictable, and honest

---

## Note to Future Me

If Go ever feels:

* verbose
* restrictive
* frustrating

Come back here.

Go is not trying to be clever.
It is trying to be **clear**.

---

