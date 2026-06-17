---
sidebar_position: 4
title: "Module 3: Generics in Go"
---

# Module 3: Generics (Type Parameters) in Go 🧬

This module covers the syntax, type constraints, built-in interfaces (`comparable`), and idiomatic design patterns for Go Generics, based on Chapter 8 of Jon Bodner's *"Learning Go (2nd Edition)"*.

---

## 1. Why Generics?

Before Go 1.18, if you wanted to write a function that operated on slices of any type (e.g. returning keys of a map, or filtering a slice), you had two choices:
1. Write separate implementations for each type (e.g., `FilterInts`, `FilterStrings`).
2. Use empty interfaces (`interface{}` or `any`) with type assertions, which bypasses compile-time type safety and incurs runtime reflection overhead.

Generics solve this by allowing functions, methods, and structs to accept **type parameters** that are resolved at compile time.

---

## 2. Basic Syntax

Here is a simple generic function that returns a slice of all keys in a map of any key/value types:

```go
package main

import "fmt"

// Keys returns a slice of the keys of map m.
// K is constrained to comparable; V can be any type.
func Keys[K comparable, V any](m map[K]V) []K {
	keys := make([]K, 0, len(m))
	for k := range m {
		keys = append(keys, k)
	}
	return keys
}

func main() {
	m := map[string]int{"one": 1, "two": 2}
	
	// Type parameters can be inferred by the compiler!
	keys := Keys(m) 
	fmt.Println(keys) // Output: [one two] (unordered)
}
```

- **`[K comparable, V any]`**: Type parameter declaration.
- **`comparable`**: A built-in constraint specifying that the type must support the `==` and `!=` operators (required for map keys).
- **`any`**: An alias for the empty interface `interface{}`, specifying that any type is allowed.

---

## 3. Generics and Interfaces

Type parameters must declare their **constraints**. A constraint is defined using a standard Go interface.

```go
type Stringer interface {
	String() string
}

// PrintAll accepts a slice of any type that implements Stringer.
func PrintAll[T Stringer](slice []T) {
	for _, v := range slice {
		fmt.Println(v.String())
	}
}
```

---

## 4. Type Terms and Approximation (`~`)

You can define interfaces with a list of allowed concrete types (type terms) to permit operations like additions or comparisons:

```go
type Number interface {
	int | int64 | float64
}

func Sum[T Number](slice []T) T {
	var total T
	for _, v := range slice {
		total += v // Allowed because all types in 'Number' support '+'
	}
	return total
}
```

### The Approximation Operator (`~`)
If you define custom types (e.g., `type ID int`), they will **not** satisfy the `Number` constraint above because they are technically different types.
To allow types whose *underlying* type matches a term, prefix the term with a tilde `~`:

```go
type Number interface {
	~int | ~int64 | ~float64
}

type ID int // Underlying type is int

func PrintSum() {
	ids := []ID{1, 2, 3}
	fmt.Println(Sum(ids)) // Works because of ~int!
}
```

---

## 5. Generic Data Structures

In addition to generic functions, you can write generic structs and types. This is highly useful for building custom collections (stacks, queues, linked lists, binary trees):

```go
type Stack[T any] struct {
	elements []T
}

func (s *Stack[T]) Push(v T) {
	s.elements = append(s.elements, v)
}

func (s *Stack[T]) Pop() (T, bool) {
	if len(s.elements) == 0 {
		var zero T // Returns the zero-value of type T
		return zero, false
	}
	v := s.elements[len(s.elements)-1]
	s.elements = s.elements[:len(s.elements)-1]
	return v, true
}
```

---

## 6. Idiomatic Guidelines: When NOT to Use Generics

Generics add complexity. Do not use them everywhere. Follow these rules from the book:

1. **Don't use generics if you just call methods on the argument**. Use a standard interface instead.
   ```go
   // Avoid:
   func WriteData[T io.Writer](w T, data []byte) { w.Write(data) }
   
   // Prefer:
   func WriteData(w io.Writer, data []byte) { w.Write(data) }
   ```
2. **Don't use generics if the implementation is different for each type**. Use method overloading via interface implementations.
3. **Use generics when building general-purpose data structures** (like queues, trees, or cache containers).
4. **Use generics when implementing algorithms on slices, maps, or channels** that are independent of the element types (like a slice helper library).
