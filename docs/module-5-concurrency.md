---
sidebar_position: 6
title: "Module 5: Concurrency in Go"
---

# Module 5: Concurrency in Go ⚡

This module covers Goroutines, Channels, multiplexing with `select`, synchronization primitives (`sync` package), the `context` package, and concurrency best practices based on Chapters 12 and 14 of Jon Bodner's *"Learning Go (2nd Edition)"*.

---

## 1. Concurrency Model: CSP

Go implements **Communicating Sequential Processes (CSP)**. The core philosophy is:
> *"Do not communicate by sharing memory; instead, share memory by communicating."*

---

## 2. Goroutines

A **goroutine** is a lightweight thread of execution managed by the Go runtime. They are highly efficient:
- They start with a tiny stack size (typically 2KB), which grows and shrinks dynamically.
- Thousands of goroutines can be multiplexed onto a small number of OS threads.
- You spawn one by prefixing a function call with the `go` keyword:

```go
go doWork()
```

---

## 3. Channels: Communication Conduits

Channels are type-safe pipelines used to send and receive data between goroutines.

### Unbuffered vs Buffered Channels
- **Unbuffered Channels** (`ch := make(chan int)`): Have a capacity of 0. Writing to an unbuffered channel blocks the sender until another goroutine reads from it. This guarantees synchronization (rendezvous).
- **Buffered Channels** (`ch := make(chan int, 10)`): Have a set capacity. Writing does not block until the buffer is full. Reading does not block until the buffer is empty.

### Channel Behavior Matrix (Critical Interview Topic)
Understanding how channels behave under different states is crucial for preventing deadlocks and panics:

| State | Read | Write | Close |
| :--- | :--- | :--- | :--- |
| **Uninitialized (`nil`)** | Blocks indefinitely | Blocks indefinitely | Panics |
| **Open & Valid** | Blocks if empty | Blocks if full | Closes successfully (wakes up readers) |
| **Closed** | Returns remaining items, then zero-values instantly | Panics | Panics |

### Checking if a Channel is Open
Receivers can use the `comma ok` syntax to check if the channel has been closed:

```go
val, ok := <-ch
if !ok {
	// Channel was closed and drained
}
```

Alternatively, use `for range` to read items until the channel is closed:
```go
for val := range ch {
	fmt.Println(val)
}
```

* **Rule of Closure**: Only the **sender** should close a channel. Closing a channel that has other active writers will trigger a panic.

---

## 4. Multiplexing with `select`

The `select` statement lets a goroutine wait on multiple communication operations. It blocks until one of its cases is ready to execute:

```go
select {
case val := <-ch1:
	fmt.Println("Received from ch1:", val)
case ch2 <- 10:
	fmt.Println("Sent to ch2")
case <-time.After(2 * time.Second):
	fmt.Println("Timed out!")
}
```

- If multiple cases are ready, `select` chooses one **pseudo-randomly** (preventing starvation).
- A `default` case makes the select non-blocking: if no channel is ready, it runs the default case immediately.

---

## 5. Loop Variables and Goroutines (Go 1.22 Update)

### The Classic Bug (Pre-Go 1.22)
Before Go 1.22, variables declared in a `for` loop were allocated once and reused. Spawning goroutines inside loops that referenced the iteration variable caused race conditions where all goroutines printed the final value:

```go
// Pre-Go 1.22 buggy code:
for _, val := range values {
	go func() {
		fmt.Println(val) // All goroutines might print the same last value!
	}()
}
```

### The Fix in Go 1.22
Since **Go 1.22**, loop variables are **scoped to each iteration**. The compiler automatically creates a new instance of the loop variables for every loop run, making the code above safe to run natively!

---

## 6. Goroutine Leaks & Graceful Cancellation

A **goroutine leak** occurs when a goroutine is spawned but remains blocked indefinitely trying to read/write to a channel that is no longer monitored. 

### The Context Package (`context`)
To prevent leaks, pass a `context.Context` to coordinate cancellation across goroutine boundaries:

```go
func Worker(ctx context.Context, jobs <-chan int) {
	for {
		select {
		case <-ctx.Done():
			// Context was cancelled or timed out! Clean up and exit.
			log.Println("Worker shutting down:", ctx.Err())
			return
		case job, ok := <-jobs:
			if !ok {
				return
			}
			process(job)
		}
	}
}
```

---

## 7. Synchronization Primitives (`sync` Package)

While channels are preferred for orchestrating data flow, Go's `sync` package is better for shared-state protections.

### `sync.WaitGroup`
Used to wait for a collection of goroutines to finish executing:

```go
var wg sync.WaitGroup

for i := 0; i < 3; i++ {
	wg.Add(1)
	go func(id int) {
		defer wg.Done()
		doWork(id)
	}(i)
}

wg.Wait() // Blocks until all 3 Done() are called
```

### `sync.Mutex` vs `sync.RWMutex`
- **`sync.Mutex`**: Mutual exclusion lock. Allows only one goroutine to access a critical section.
- **`sync.RWMutex`**: Reader/Writer lock. Multiple readers can lock concurrently (`RLock`), but only one writer can lock exclusively (`Lock`). Ideal for read-heavy resources.

```go
type SafeMap struct {
	mu sync.RWMutex
	data map[string]string
}

func (s *SafeMap) Get(key string) string {
	s.mu.RLock()
	defer s.mu.RUnlock()
	return s.data[key]
}
```

---

## 8. Detecting Race Conditions

Always test your concurrent applications for data races using Go's built-in **Race Detector**:

```bash
go test -race ./...
```
*(Never run a binary built with `-race` in a production environment, as it adds significant CPU and memory overhead).*
