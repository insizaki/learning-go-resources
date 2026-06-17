---
sidebar_position: 2
title: "Module 1: Go Modules & Setup"
---

# Module 1: Go Modules & Environment Setup 📦

This module covers the core environment setup, Go module architecture, dependency management, project layouts, and development tooling based on Chapters 1, 10, and 11 of Jon Bodner's *"Learning Go (2nd Edition)"*.

---

## 1. Repositories, Modules, and Packages

Go organizes code using three levels:
1. **Repository**: The version control repository (e.g., Git repository on GitHub).
2. **Module**: A collection of related Go packages versioned together as a single unit. A repository typically contains exactly one module, represented by a `go.mod` file in its root.
3. **Package**: A single directory containing one or more Go source files. Files in the same package must share the same package declaration at the top of the file (e.g., `package main` or `package auth`).

---

## 2. Working with `go.mod`

To initialize a new Go module in a directory, use:

```bash
go mod init github.com/username/my-go-backend
```

This creates a `go.mod` file. A typical `go.mod` contains:

```go
module github.com/username/my-go-backend

go 1.22.0

require (
	github.com/google/uuid v1.6.0
	github.com/lib/pq v1.10.9 // indirect
)
```

- **`module` directive**: Sets the module's import path.
- **`go` directive**: Specifies the minimum Go version required to compile this module. Since Go 1.21, this directive is strictly enforced, and Go toolchains will download the correct compiler version if needed.
- **`require` directive**: Lists direct dependencies and their versions.
- **`// indirect` comment**: Indicates that the dependency is not imported directly in your project code, but is required by another dependency.

---

## 3. Dependency Lifecycle Management

### Installing Dependencies
To download and add a dependency to your module:

```bash
# Fetch the latest minor/patch release
go get github.com/google/uuid

# Fetch a specific semantic version
go get github.com/google/uuid@v1.4.0
```

### The Lockfile: `go.sum`
When you run `go get`, Go automatically creates/updates `go.sum`.
* **What it is**: A list of cryptographic SHA-256 hashes of every dependency version downloaded.
* **Why it matters**: It ensures **reproducible builds** and protects against tampering. If a dependency's code changes on the repository host without the version tag changing, Go will flag a checksum mismatch and fail to build.
* **Rule**: Both `go.mod` and `go.sum` must be committed to version control.

### Cleaning Up with `go mod tidy`
When you add or remove imports in your `.go` source files, Go does not update `go.mod` instantly. Run:

```bash
go mod tidy
```

This command:
1. Scans all `.go` files in the module.
2. Adds requirements to `go.mod` for any imported packages not yet listed.
3. Removes dependencies from `go.mod` that are no longer imported in the code.
4. Cleans up `go.sum`.

### Vendoring
By default, Go downloads modules into the global cache on your local system (`$GOPATH/pkg/mod`). If you want to bundle all source code dependencies locally:

```bash
go mod vendor
```

This downloads copies of all required packages into a local `vendor/` directory.
To build using local vendor folders:
```bash
go build -mod=vendor
```

---

## 4. Code Organization & Project Layouts

Go does not enforce a rigid folder structure, but the community has adopted a standard layout for backend servers:

```text
my-go-backend/
├── cmd/
│   └── server/
│       └── main.go       # Entry point of the application
├── internal/
│   ├── auth/            # Internal packages (cannot be imported outside)
│   │   ├── handler.go
│   │   └── service.go
│   └── database/
│       └── db.go
├── pkg/                 # Public packages that can be imported by other projects
│   └── config/
│       └── config.go
├── go.mod
├── go.sum
└── Makefile
```

### The `internal` Package Rule
Any package placed inside a folder named `internal/` can only be imported by packages within the same module parent tree. The Go compiler enforces this rule at build time, preventing external code from depending on your private implementation details.

---

## 5. Development Tooling

Go provides a robust set of built-in commands:
- **`go run main.go`**: Compiles the source files into a temporary binary and runs it immediately. Ideal for local testing.
- **`go build -o server ./cmd/server`**: Compiles the packages and outputs an executable binary file named `server`.
- **`go fmt ./...`**: Formats all Go files in your project according to standard style guidelines.
- **`go vet ./...`**: Runs static checks on compiler-valid code to find common programmer mistakes (such as passing wrong parameters to `Printf`).

### Code Quality Scanners (Linters)
While `go vet` is useful, production codebases use more advanced linters:
1. **`goimports`**: Enhances `go fmt` by automatically adding missing imports and removing unused ones.
2. **`golangci-lint`**: The industry standard lint aggregator. It runs multiple linters (like `staticcheck`, `errcheck`, `unused`) concurrently.
   To run locally:
   ```bash
   golangci-lint run
   ```

### Security Scanning with `govulncheck`
Introduced in Go 1.18+ and updated, `govulncheck` is a security tool that scans your codebase and dependency tree for known vulnerabilities listed in the Go Vulnerability Database.
To install and run:
```bash
go install golang.org/x/vuln/cmd/govulncheck@latest
govulncheck ./...
```
*(This scans only the functions that your binary actually calls, avoiding false-positive warnings from unused code in dependencies).*
