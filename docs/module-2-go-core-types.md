---
sidebar_position: 3
title: "Module 2: Go Core Types & Methods"
---

# Module 2: Go Core Types, Methods & Interfaces 🧩

This module covers the core types, slices, maps, structs, pointers, method design, interfaces, and structural composition based on Chapters 2, 3, 5, 6, and 7 of Jon Bodner's *"Learning Go (2nd Edition)"*.

---

## 1. Predeclared Types & Declarations

Go is a statically typed language. Every variable has a defined type at compile time.

### Shadowing
If you declare a variable inside an inner block (like an `if` block or function) with the same name as one in an outer block, the inner variable **shadows** the outer one:

```go
func main() {
    x := 10
    if x > 5 {
        x := 5 // Shadows outer x
        fmt.Println("Inner:", x) // Prints 5
    }
    fmt.Println("Outer:", x) // Prints 10
}
```
*Avoid shadowing variables (especially errors) to prevent silent logic bugs.*

### Explicit Conversions
Go **never** performs implicit type conversions. You must always convert types explicitly:

```go
var x int = 10
var y float64 = 30.5
// var z float64 = x + y // Compile error!
var z float64 = float64(x) + y // Correct
```

---

## 2. Slices: Internals and Resizing

A slice is a wrapper around an underlying array. In memory, a slice is a 3-word structure containing:
1. A **pointer** to the first element of the underlying array.
2. The **length (`len`)**: The number of elements currently in the slice.
3. The **capacity (`cap`)**: The total capacity of the underlying array from the slice's starting point.

```go
s := make([]int, 3, 5) // Length 3, Capacity 5
```

### The `append` Lifecycle
When you append to a slice, Go checks if `len == cap`.
- If `len < cap`, it writes the new element to the next slot in the underlying array and increments `len`.
- If `len == cap`, Go allocates a **new, larger array** (typically 2x the size for smaller slices), copies the existing elements over, updates the slice's internal pointer, and appends the new element.

```go
var s []int          // nil slice (len: 0, cap: 0, ptr: nil)
s = append(s, 10)    // Allocates new array
```

### Memory Leak gotchas: Slicing Slices
When you take a slice of an existing slice (`s2 := s[1:3]`), both slices share the **same underlying array**.
- **The Issue**: If you slice a small chunk out of a massive slice, the garbage collector cannot free the massive underlying array because the small slice still retains a pointer to it.
- **The Fix**: Use `copy()` to copy only the needed elements to a new slice with its own backing array.

```go
// Memory leaky:
hugeData := getHugeSlice()
smallChunk := hugeData[0:2] // backing array is still in memory

// Safe:
smallChunk := make([]int, 2)
copy(smallChunk, hugeData[0:2]) // hugeData can now be garbage collected
```

---

## 3. Maps: Usage and Sets

A map is an unordered collection of key-value pairs implemented as a hash table.

### Reading with comma ok Idiom
If you read a key that doesn't exist in a map, Go returns the type's **zero value**. To check if the key was actually present:

```go
m := map[string]int{"status": 200}
val, ok := m["unknown"]
if !ok {
    fmt.Println("Key does not exist!") // ok is false
}
```

### Implementing Sets
Go does not have a built-in Set collection. The idiomatic way to implement a Set is to use a map with a `struct{}` value type.
* **Why `struct{}`?** An empty struct allocates `0 bytes` of memory, making it highly efficient.

```go
set := make(map[string]struct{})
set["item1"] = struct{}{}

if _, ok := set["item1"]; ok {
    fmt.Println("Found in set!")
}
```

---

## 4. Structs & Layout Tags

Structs compile fields into a contiguous block of memory.

### Struct Tags
Struct tags append metadata to fields, widely used for JSON and database mapping:

```go
type User struct {
	ID    int    `json:"id"`
	Email string `json:"email,omitempty"` // Omitted from JSON if zero-value
}
```

---

## 5. Pointers & Parameters

Go is strictly **Call-by-Value**.
When you pass a variable to a function, Go creates a copy of the value.
- If you pass an `int`, the integer value is copied.
- If you pass a pointer (`*int`), the memory address pointer is copied, allowing you to modify the original value.

### Pointers in Slices vs Maps
- **Slices**: Modifying elements of a slice inside a function modifies the caller's slice. However, appending to the slice does not affect the caller's slice length/capacity because the slice header itself is copied by value.
- **Maps**: A map is a pointer to a runtime `hmap` structure. Passing a map to a function copies the pointer, meaning insertions/deletions inside the function affect the caller's map directly.

---

## 6. Methods: Receiver Design

Methods are functions attached to a specific type:

```go
type Counter struct {
	Count int
}

// Value Receiver (copies the struct, cannot modify caller state)
func (c Counter) GetValue() int {
	return c.Count
}

// Pointer Receiver (passes pointer, can modify caller state)
func (c *Counter) Increment() {
	c.Count++
}
```

### Rule of Receiver Choice
- Use a **pointer receiver** if the method needs to modify the receiver's state, or if the struct contains heavy data fields (to avoid copy overhead).
- If one method of a struct uses a pointer receiver, **all** methods of that struct should use a pointer receiver for consistency.

---

## 7. Interfaces: Structural Typing

Go interfaces implement **structural duck typing**. If a type defines all methods of an interface, it implicitly implements that interface without requiring explicit declarations.

```go
type Logger interface {
	Log(msg string)
}

type ConsoleLogger struct{}

func (cl ConsoleLogger) Log(msg string) {
	fmt.Println(msg)
}
// ConsoleLogger implicitly implements Logger.
```

### Interface nil Trap
An interface in Go is represented as a double-pointer under the hood: `(type, value)`.
- An interface is only `nil` if both its `type` and `value` are `nil`.
- **The Bug**: Assigning a nil pointer of a concrete type to an interface variable makes the interface **non-nil**, causing unexpected failures in `if err != nil` checks.

```go
var err *MyCustomError = nil
var x error = err
fmt.Println(x == nil) // Prints FALSE! (Type is *MyCustomError, Value is nil)
```
* **Best Practice**: Always return the standard `error` interface directly instead of a pointer to a concrete error struct.

### Composition over Inheritance
Go does not support class inheritance. Instead, compose behaviors using struct embedding:

```go
type Employee struct {
	User // Embeds User struct fields and methods
	Role string
}
```
*This promotes fields and methods of `User` to `Employee` while preserving encapsulation.*
