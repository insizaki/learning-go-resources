---
sidebar_position: 9
title: "Module 8: Software Testing"
---

# Module 8: Software Testing & Fuzzing in Go 🧪

This module covers the standard `testing` package, table-driven test patterns, web handler testing using `httptest`, native fuzzing, and benchmarking, based on Chapter 15 of Jon Bodner's *"Learning Go (2nd Edition)"*.

---

## 1. Testing Foundations

Go includes a built-in testing library. All test files must end with the suffix `_test.go` and live in the same directory as the package code they are testing.

### Test Function Signature
A basic test function must start with the prefix `Test` followed by a capitalized word and accept a pointer to `testing.T`:

```go
package math

import "testing"

func TestAdd(t *testing.T) {
	result := Add(2, 3)
	expected := 5
	if result != expected {
		// t.Errorf logs the failure and continues executing other tests
		t.Errorf("Add(2, 3) failed; got %d, expected %d", result, expected)
	}
}
```

- **`t.Errorf` / `t.Error`**: Marks the test as failed but continues running remaining test assertions in the current function.
- **`t.Fatalf` / `t.Fatal`**: Marks the test as failed and stops execution of the current test function immediately. Useful if a prerequisite step fails (e.g. database setup).

---

## 2. Table-Driven Tests

The standard, idiomatic way to write multiple test assertions in Go is using **table-driven tests**. You define an anonymous struct slice describing input values and expected outputs, then run them in a loop:

```go
func TestDivide(t *testing.T) {
	// 1. Define test cases
	tests := []struct {
		name        string
		numerator   float64
		denominator float64
		expected    float64
		expectErr   bool
	}{
		{"normal division", 10, 2, 5, false},
		{"divide by zero", 10, 0, 0, true},
		{"negative division", -6, 2, -3, false},
	}

	// 2. Loop and run sub-tests using t.Run()
	for _, tc := range tests {
		t.Run(tc.name, func(t *testing.T) {
			result, err := Divide(tc.numerator, tc.denominator)
			
			if tc.expectErr {
				if err == nil {
					t.Fatalf("expected error but got nil")
				}
				return
			}
			
			if err != nil {
				t.Fatalf("unexpected error: %v", err)
			}
			
			if result != tc.expected {
				t.Errorf("got %f, expected %f", result, tc.expected)
			}
		})
	}
}
```

- **`t.Run`**: Creates a sub-test, which makes it easy to locate exactly which case failed in your IDE or terminal output.

---

## 3. Comparing Complex Objects (`go-cmp`)

Comparing large, nested structs or slices using standard `==` or reflection can be tedious. The idiomatic Go package for comparison is **`go-cmp`**:

```go
import "github.com/google/go-cmp/cmp"

func TestGetUser(t *testing.T) {
	got := GetUserByID(42)
	expected := &User{ID: 42, Name: "Alice", Roles: []string{"admin", "user"}}
	
	// cmp.Diff returns a readable string diff if objects do not match
	if diff := cmp.Diff(expected, got); diff != "" {
		t.Errorf("GetUserByID() mismatch (-expected +got):\n%s", diff)
	}
}
```

---

## 4. HTTP Handler Testing (`httptest`)

To test HTTP endpoint handlers without spinning up a live network socket port, use the standard library's **`net/http/httptest`** package.

It provides `httptest.ResponseRecorder` which implements `http.ResponseWriter` to record outbound response details:

```go
func TestUserHandler(t *testing.T) {
	// 1. Create a request payload
	req, err := http.NewRequest("GET", "/users?limit=5", nil)
	if err != nil {
		t.Fatal(err)
	}

	// 2. Initialize the ResponseRecorder
	rr := httptest.NewRecorder()
	
	// 3. Invoke the handler function directly
	handler := http.HandlerFunc(GetUserHandler)
	handler.ServeHTTP(rr, req)

	// 4. Verify HTTP Response code
	if rr.Code != http.StatusOK {
		t.Errorf("handler returned wrong status code: got %v want %v", rr.Code, http.StatusOK)
	}

	// 5. Verify HTTP Response body
	expected := `{"status":"active"}`
	if rr.Body.String() != expected {
		t.Errorf("handler returned unexpected body: got %v want %v", rr.Body.String(), expected)
	}
}
```

---

## 5. Built-in Go Fuzzing

Fuzzing is a technique where the test runner generates random input values to find edge-case crashes (like buffer overflows, panics, or parsing bugs) that you might not have thought to write in table tests.

### Fuzz Function Signature
Fuzz tests start with the prefix `Fuzz` and take a pointer to `testing.F`:

```go
func FuzzParseJSON(f *testing.F) {
	// Add seed inputs for the fuzzer to start with
	f.Add([]byte(`{"name":"Alice"}`))
	
	f.Fuzz(func(t *testing.T, data []byte) {
		// Run function under test with generated random data
		ParseJSON(data) // Checks if it panics or throws memory errors
	})
}
```

Run fuzzing for a set duration:
```bash
go test -fuzz=FuzzParseJSON -fuzztime=30s
```

---

## 6. Benchmarking

Use benchmarks to measure the speed, throughput, and memory allocations of your algorithms:

```go
func BenchmarkHashPassword(b *testing.B) {
	for i := 0; i < b.N; i++ {
		HashPassword("my-secure-password")
	}
}
```

Run benchmarks using:
```bash
go test -bench=. -benchmem
```
* **`-benchmem`**: Displays memory allocations per operation.

---

## 7. Test Coverage

Generate visual summaries of which lines of code are executed during tests:

```bash
# Generate coverage file
go test -coverprofile=coverage.out ./...

# Open coverage visualization in web browser
go tool cover -html=coverage.out
```
This shows a browser view highlighting untested code branches in red and covered code paths in green.
