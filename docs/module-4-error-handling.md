---
sidebar_position: 5
title: "Module 4: Error Handling"
---

# Module 4: Idiomatic Error Handling in Go ⚠️

This module covers the core patterns of error handling, error wrapping, error checking (`errors.Is`/`errors.As`), panic, recover, and custom error tracing based on Chapter 9 of Jon Bodner's *"Learning Go (2nd Edition)"*.

---

## 1. Errors Are Values

In Go, errors are not exceptions. They are regular values returned from functions as the last return argument. The caller is responsible for checking if the error is non-nil and handling it:

```go
f, err := os.Open("config.json")
if err != nil {
	// Handle error immediately and return/bubble up
	return fmt.Errorf("failed to open config: %w", err)
}
defer f.Close()
```

### The `error` Interface
The built-in `error` type is a simple interface:

```go
type error interface {
	Error() string
}
```
Any type that implements `Error() string` can be used as an error.

---

## 2. Creating Errors

There are two primary ways to create simple errors:
1. **`errors.New`**: For static text messages.
2. **`fmt.Errorf`**: For dynamic text with formatting.

```go
var ErrNotFound = errors.New("resource not found")

func FetchUser(id int) (*User, error) {
	if id <= 0 {
		return nil, fmt.Errorf("invalid user id: %d", id)
	}
	// ...
}
```

---

## 3. Sentinel Errors vs Custom Error Types

### Sentinel Errors
A sentinel error is a pre-declared package-level error variable (like `sql.ErrNoRows` or `io.EOF`). They signal that a specific state was reached.
* **Checking**: Checked using `errors.Is` (for wrapped errors) or equality `err == ErrNotFound`.

### Custom Error Types
When you need to return metadata alongside the error description (e.g., request validation error details, HTTP status code mappings), define a custom struct type:

```go
type ValidationError struct {
	Field   string
	Message string
}

func (ve ValidationError) Error() string {
	return fmt.Sprintf("validation failed on field '%s': %s", ve.Field, ve.Message)
}
```

---

## 4. Error Wrapping and Unwrapping

When bubble-up errors to caller routines, it is crucial to add contextual details (like which database row failed, or which handler failed) while preserving the original error for debugging.

### Wrapping with `%w`
Use `fmt.Errorf` with the `%w` format verb to wrap an existing error:

```go
func QueryDatabase() error {
	_, err := db.Exec("SELECT ...")
	if err != nil {
		// Wraps db driver error
		return fmt.Errorf("database query execution failed: %w", err)
	}
	return nil
}
```

### Checking Wrapped Errors: `errors.Is`
Use `errors.Is` to check if a wrapped error chain contains a specific sentinel error target:

```go
err := QueryDatabase()
if errors.Is(err, sql.ErrNoRows) {
	// Execute logic for no rows found
}
```

### Extracting Custom Errors: `errors.As`
Use `errors.As` to check if a wrapped error chain contains a custom error type, and extract it if found:

```go
err := ProcessInput()
var valErr ValidationError
if errors.As(err, &valErr) {
	// valErr is now populated with the matched custom error fields
	fmt.Println("Error field:", valErr.Field)
}
```
*Note: Always pass a pointer to the variable (`&valErr`) when using `errors.As`.*

### Wrapping Multiple Errors: `errors.Join`
Introduced in Go 1.20, `errors.Join` allows you to wrap multiple errors together (for example, if a loop encounters multiple failures, or when closing multiple resources):

```go
var errs error
for _, job := range jobs {
	if err := run(job); err != nil {
		errs = errors.Join(errs, err)
	}
}
```

---

## 5. Defer, Panic, and Recover

### When to Panic
A panic halts the normal control flow of a goroutine, runs deferred functions, and crashes the program.
* **Rule**: Use panic **only** for unrecoverable developer errors that occur during application startup (e.g., failing to parse configuration or bind a port) or indicating programming bugs (like array out of bounds).
* **Never** use panic for normal API runtime errors (like invalid JSON, database timeouts, or unauthorized calls). Return standard `error` values instead.

### Recovering from Panic
A call to the built-in `recover()` inside a **deferred function** halts the panic sequence and retrieves the panic value.
In a backend web server, recover is used in middleware to prevent a single faulty request panic from crashing the entire server process:

```go
func RecoveryMiddleware(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		defer func() {
			if rval := recover(); rval != nil {
				log.Printf("Recovered from panic: %v", rval)
				// Output stack trace if possible
				w.WriteHeader(http.StatusInternalServerError)
				w.Write([]byte("Internal Server Error"))
			}
		}()
		
		next.ServeHTTP(w, r)
	})
}
```
