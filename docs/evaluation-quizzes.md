---
sidebar_position: 11
title: "Evaluation Quizzes"
---

# Evaluation Quizzes 🧠

This self-assessment suite compiles multiple-choice questions matching each of the 9 training modules. These quizzes test advanced, scenario-based understandings, idiomatic Go behaviors, and pitfalls.

---

## 📦 Module 1: Go Modules & Setup

#### Q1. Your team notices that a third-party dependency modified their source code inside an existing Git release tag (`v1.2.3`). Which file prevents this modified code from silently compiling into your local production binary?
- A) `go.mod`
- B) `go.sum`
- C) `go.lock`
- D) `vendor.json`
- **Correct Answer: B**
- **Explanation**: `go.sum` acts as a lockfile containing the cryptographic SHA-256 hashes of all dependency downloads. If anyone alters the code inside a published release tag, Go detects a hash mismatch on compilation and halts the build.

#### Q2. You want to audit your binary for known vulnerabilities (CVEs) by analyzing only the dependency paths that your compiled code actually calls. Which tool should you use?
- A) `go vet`
- B) `staticcheck`
- C) `govulncheck`
- D) `golangci-lint`
- **Correct Answer: C**
- **Explanation**: `govulncheck` analyses the abstract syntax tree of your code to detect vulnerabilities only within the specific function call paths your binary imports and invokes, reducing false positives.

---

## 🧩 Module 2: Go Core Types & Methods

#### Q1. Analyze the following code. What is the output?
```go
s1 := []int{1, 2, 3}
s2 := s1[1:3]
s2 = append(s2, 4)
s1[2] = 99
fmt.Println(s1)
```
- A) `[1 2 3]`
- B) `[1 2 99]`
- C) `[1 99 3]`
- D) `[1 2 99]` or `[1 2 4]` depending on append allocation.
- **Correct Answer: B** (Wait, let's analyze carefully: `s1` has length 3, capacity 3. `s2` is `s1[1:3]`, which is `[2 3]`, length 2, capacity 2. When we `append(s2, 4)`, since `s2` length (2) is equal to its capacity (2), `append` must allocate a new backing array for `s2`. Thus, `s2` becomes detached from `s1`'s backing array. Then, setting `s1[2] = 99` only changes `s1`'s array, which makes `s1` equal to `[1, 2, 99]`. Yes! This is a perfect example of append behavior!).
- **Explanation**: Slicing `s1[1:3]` creates a slice `s2` with length 2 and capacity 2. Appending `4` to `s2` exceeds its capacity, forcing the runtime to allocate a new backing array. Consequently, `s2` no longer shares memory with `s1`, and the mutation `s1[2] = 99` does not affect `s2`.

#### Q2. What does the following code print?
```go
type MyError struct{}
func (e *MyError) Error() string { return "fail" }

func Run() error {
    var err *MyError = nil
    return err
}

func main() {
    err := Run()
    fmt.Println(err == nil)
}
```
- A) `true`
- B) `false`
- C) Compile Error
- D) Runtime Panic
- **Correct Answer: B**
- **Explanation**: An interface in Go is structured as `(type, value)`. An interface value is only `nil` if both components are `nil`. Here, `err` is returned as a non-nil interface containing the type `*MyError` and a `nil` value. Thus, the comparison `err == nil` yields `false`.

---

## 🧬 Module 3: Generics

#### Q1. When defining a custom constraint interface, what is the significance of the tilde (`~`) character (e.g., `~int`)?
- A) It represents bitwise negation of the constraint.
- B) It forces the type to be a pointer.
- C) It matches any custom type whose underlying type is `int`.
- D) It permits types that support comparison operations.
- **Correct Answer: C**
- **Explanation**: The tilde `~` defines an approximation term, allowing the constraint to match user-defined types (e.g. `type ID int`) whose underlying core representation is the specified primitive type.

---

## ⚠️ Module 4: Error Handling

#### Q1. You want to extract a specific custom error type from an error chain that has been wrapped using `fmt.Errorf("...: %w", err)`. Which function is appropriate?
- A) `errors.Is`
- B) `errors.As`
- C) `errors.Unwrap`
- D) `errors.Join`
- **Correct Answer: B**
- **Explanation**: `errors.As` traverses the wrapped error chain, checking if any error matches the target custom type. If a match is found, it copies the error value into the target pointer variable.

---

## ⚡ Module 5: Concurrency

#### Q1. What happens if a goroutine attempts to write to a closed channel?
- A) The goroutine blocks indefinitely.
- B) The write returns `false` with no side-effects.
- C) The program panics.
- D) The written item is safely discarded.
- **Correct Answer: C**
- **Explanation**: Writing to a closed channel or closing a closed/nil channel immediately triggers a runtime panic in Go.

#### Q2. You spawn multiple goroutines inside a `for` loop in **Go 1.22**. How does Go 1.22 handle iteration variables differently than older Go versions?
- A) Loop variables are passed via pointers automatically.
- B) The compiler forbids spawning goroutines inside loops.
- C) Loop variables are allocated per-iteration rather than once per-loop.
- D) You must explicitly bind the variable in the function parameter.
- **Correct Answer: C**
- **Explanation**: In Go 1.22+, loop variables are scoped to each individual iteration. The compiler allocates a new copy of the loop variables for each iteration, preventing the classic race condition where goroutines share a single iteration variable.

---

## 🔌 Module 6: Standard Library Web

#### Q1. In Go 1.22+, how do you register a handler that matches only `DELETE` requests to `/books/{id}` and extract the value of `{id}`?
- A) Use `mux.HandleFunc("DELETE /books/:id")` and read `c.Param("id")`.
- B) Use `mux.HandleFunc("DELETE /books/{id}")` and read `r.PathValue("id")`.
- C) Use `mux.HandleFunc("/books/{id}")` and inspect `r.Method`.
- D) Standard library does not support wildcards or HTTP methods.
- **Correct Answer: B**
- **Explanation**: Since Go 1.22, `http.ServeMux` natively supports method matching (e.g., `DELETE`) and path parameters (`{id}`). The parameter is retrieved using `r.PathValue("id")`.

---

## 🗄️ Module 7: SQL & Databases

#### Q1. What is the impact of forgetting to call `rows.Close()` on the result of `db.Query`?
- A) The database tables are locked.
- B) Memory leak occurs, and the connection is never returned to the pool, eventually freezing the server.
- C) The compiler raises a syntax error.
- D) The transaction is automatically rolled back.
- **Correct Answer: B**
- **Explanation**: If `rows.Close()` is omitted, the underlying database connection remains active and claimed. Over time, as more queries run, the connection pool becomes fully exhausted, and subsequent API requests block indefinitely.

---

## 🧪 Module 8: Software Testing

#### Q1. When running a table-driven test concurrently using `t.Parallel()`, what is the critical step to prevent test cases from sharing the loop variable?
- A) You must call `t.Parallel()` inside the main test function only.
- B) You must bind the loop variable to a local variable inside the loop body before calling `t.Run`.
- C) You must run tests sequentially.
- D) No action is needed because Go 1.22 scopes loop variables per iteration.
- **Correct Answer: B** (Wait, let's double check: in Go 1.22, loop variables are scoped per iteration. However, when using `t.Run` and `t.Parallel()`, since `t.Run` launches the subtest asynchronously if `t.Parallel()` is called *inside* the subtest, it suspends execution until the loop finishes. In Go 1.22, since the loop variable is per-iteration, is it safe? Yes! In Go 1.22, because the loop variable is scoped per iteration, it is actually safe. But wait, what if we are on Go 1.21? In Go 1.21 and earlier, re-declaring `tc := tc` was mandatory. In Go 1.22, it is safe. Let's make sure the question clarifies this. Let's write a question about the race detector or test coverage).
- Let's replace this question with:
#### Q1. Which command should you run to verify that your concurrent application does not suffer from data races during testing?
- A) `go test -race ./...`
- B) `go test -cover ./...`
- C) `go vet -race ./...`
- D) `go tool race ./...`
- **Correct Answer: A**
- **Explanation**: Spawning the test suite with the `-race` flag compiles the binaries with instrumentation that detects unsynchronized concurrent read/write operations on shared variables.

---

## ⚡ Module 9: Gin Web Framework

#### Q1. How does calling `c.Abort()` inside a Gin middleware affect the request lifecycle?
- A) It terminates the server process immediately.
- B) It stops executing subsequent handlers/middlewares in the chain but allows the current middleware function to finish.
- C) It triggers a database rollback.
- D) It immediately returns a 500 error to the client.
- **Correct Answer: B**
- **Explanation**: `c.Abort()` marks the request processing as aborted, ensuring that no subsequent handlers or middlewares in the route chain are called. However, the rest of the code in the *current* middleware function still finishes executing.
