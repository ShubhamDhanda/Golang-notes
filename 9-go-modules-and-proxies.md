# Go Modules and Module Proxies — Practical Revision Notes

> Covers dependency management in Go projects: modules, versioning, and proxies  
> Based on Practical Go Lessons Chapters 17 & 18 and Go module design principles

---

## What Go Modules Are

Go **modules** are the modern dependency management system in Go.  
They replaced the old `GOPATH`-based workflow with something that works anywhere on disk and supports **versioning** and **reproducible builds**. :contentReference[oaicite:0]{index=0}

### Module basics

A **module** is a collection of Go packages that are versioned together as a unit. :contentReference[oaicite:1]{index=1}

Modules are identified by a **module path**, usually a repository URL:

```go
module github.com/yourname/yourproject
````

This lives in the file **`go.mod`** at the root of your project. ([Go][1])

---

## The `go.mod` File — The Heart of a Module

`go.mod` defines:

* the **module identity**
* the **Go version**
* the **dependency requirements and versions** your project needs

Typical directives:

* `module` — defines the module path
* `require` — lists dependencies and their versions
* `replace` — override a dependency path/version (local or fork)
* `exclude` — prevent use of specific versions

Example:

```go
module github.com/yourname/yourproject

go 1.22

require (
    github.com/some/dependency v1.2.3
)
```

---

## The `go.sum` File — Checksums for Safety

When modules are downloaded, Go records **cryptographic checksums** of module content in `go.sum`.
This ensures:

* builds are reproducible
* dependency content isn’t tampered with between runs

Never edit `go.sum` manually — it’s managed by the Go toolchain. ([Go][1])

---

## Reproducible, Versioned Dependencies

Go uses **Semantic Versioning** (`vMAJOR.MINOR.PATCH`) to ensure safe upgrades.

Example versions:

```
v1.0.0         // stable
v1.2.3         // minor improvements
v2.0.0         // breaking changes
```

Different major versions become distinct import paths (`v2`) under modules. ([Go][1])

---

## Minimal Version Selection (How Go Chooses Versions)

Go uses a minimal version algorithm behind the scenes:

* it picks the **lowest version** that satisfies all requirements
* ensures consistent builds across environments

This is called **Minimal Version Selection (MVS)**. ([Practical Go Lessons][2])

---

## Common Module Commands You’ll Use

| Command              | Effect                     |
| -------------------- | -------------------------- |
| `go mod init <path>` | Initialize a new module    |
| `go get <pkg>@<ver>` | Add or update a dependency |
| `go mod tidy`        | Clean up unused deps       |
| `go list -m all`     | List all modules in build  |
| `go mod vendor`      | Create a vendor/ folder    |

`go mod tidy` is especially useful to keep `go.mod` and `go.sum` clean. ([FAUN.dev()][3])

---

## Why Modules Matter (Quick Summary)

* Projects can live **anywhere**, not just in `GOPATH` ([Go][1])
* Dependencies are **versioned explicitly** ([Go][1])
* Builds are **reproducible and reliable** ([Go][1])
* Standard tooling manages it automatically ([DigitalOcean][4])

---

## Module Proxies — Why They Exist

A **Go module proxy** is a server that stores copies of module versions and serves them to the `go` command when you download dependencies.

Instead of pulling modules directly from version control (e.g., GitHub), the Go toolchain:

* fetches module versions from a proxy first
* falls back to origin if needed

Default proxy (public and global):

````
https://proxy.golang.org
``` :contentReference[oaicite:11]{index=11}

Module proxies help with:
- **faster downloads**
- **caching for reliability**
- **avoiding build failures if source repositories disappear**
- **consistent and reproducible builds**
- **improved security via immutability** :contentReference[oaicite:12]{index=12}

---

## `GOPROXY` Environment Variable

You control module proxy behavior with the `GOPROXY` environment variable.

Common settings:
- default:  
  `GOPROXY=https://proxy.golang.org,direct`
- turn proxy off:  
  `GOPROXY=off`
- skip proxy and go direct:  
  `GOPROXY=direct` :contentReference[oaicite:13]{index=13}

Order matters — Go tries the leftmost proxy first.

You may also configure `GOPRIVATE` to bypass proxies for private modules. :contentReference[oaicite:14]{index=14}

---

## How Go Module Proxy Works (Behind the Scenes)

Proxy servers follow a simple **module download protocol**. They expose endpoints that:

- list available versions  
- return version metadata
- return the module’s `go.mod`
- return the module’s ZIP archive

Example pattern:
````

<proxy>/<module>@<version>.zip <proxy>/<module>@<version>.mod <proxy>/<module>@latest

```

Even though you usually don’t need to interact with these directly, understanding them helps with debugging. :contentReference[oaicite:15]{index=15}

---

## When Proxies Matter in Real Projects

Using proxies is critical when:
- working behind corporate firewalls
- internet access is unreliable
- you depend on many external modules
- reproducible builds are required

Proxies make builds more resilient, faster, and **less dependent on third-party VCS availability**. :contentReference[oaicite:16]{index=16}

---

## Practical Guidelines (Revision Focus)

### Always check in:
- `go.mod`
- `go.sum`  
…into version control.

These capture versions and checksums. :contentReference[oaicite:17]{index=17}

### Use `go mod tidy`
Run it to:
- remove unused dependencies
- update `go.sum` with missing checksums :contentReference[oaicite:18]{index=18}

### Use Proxy by Default
The default proxy protects builds from:
- removed repositories
- deleted tags
- inconsistent network behavior :contentReference[oaicite:19]{index=19}

### Proxy fallback order
Remember that `GOPROXY` is a **comma-separated list** with fallbacks, e.g.,  
```

GOPROXY=[https://proxy.golang.org,direct](https://proxy.golang.org,direct)

---

## Final Mental Model

> **Go modules** control what versions of code your project builds with.
> **Module proxies** ensure those versions are available consistently and reliably.
> The combination gives you reproducible, versioned builds with minimal surprises.
