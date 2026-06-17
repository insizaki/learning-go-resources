---
sidebar_position: 12
title: "Practical Challenges"
---

# Practical Coding Challenges 💻

Test your hands-on skills with these three real-world coding challenges. We provide a **problem description**, a **starter code template**, and a **reference solution**.

---

## 🛠️ Challenge 1: Concurrent Rate-Limiter Middleware

### Problem Statement
Build a thread-safe rate limiter middleware for an HTTP server. 
- Track requests per Client IP.
- Allow a maximum of **5 requests per minute** per IP.
- If a client exceeds the limit, return `429 Too Many Requests`.
- Ensure it is safe to access concurrently by multiple goroutines.
- Implement a background cleaner goroutine that clears old rate-limiting entries every 1 minute to prevent memory leaks.

### Starter Template
```go
package main

import (
	"net/http"
	"sync"
	"time"
)

type Visitor struct {
	LastSeen time.Time
	Count    int
}

type RateLimiter struct {
	mu       sync.Mutex
	visitors map[string]*Visitor
}

func NewRateLimiter() *RateLimiter {
	rl := &RateLimiter{
		visitors: make(map[string]*Visitor),
	}
	// TODO: Spawn background cleanup goroutine
	return rl
}

func (rl *RateLimiter) LimitMiddleware(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		ip := r.RemoteAddr // Use RemoteAddr as client identifier
		
		// TODO: Implement thread-safe limit check
		
		next.ServeHTTP(w, r)
	})
}
```

### Reference Solution
```go
package main

import (
	"log"
	"net"
	"net/http"
	"sync"
	"time"
)

type Visitor struct {
	LastSeen time.Time
	Count    int
}

type RateLimiter struct {
	mu       sync.Mutex
	visitors map[string]*Visitor
}

func NewRateLimiter() *RateLimiter {
	rl := &RateLimiter{
		visitors: make(map[string]*Visitor),
	}
	// Spawn cleaner running in background
	go rl.cleanupLoop()
	return rl
}

func (rl *RateLimiter) cleanupLoop() {
	ticker := time.NewTicker(1 * time.Minute)
	for range ticker.C {
		rl.mu.Lock()
		for ip, v := range rl.visitors {
			// Remove entries inactive for more than 2 minutes
			if time.Since(v.LastSeen) > 2*time.Minute {
				delete(rl.visitors, ip)
			}
		}
		rl.mu.Unlock()
	}
}

func (rl *RateLimiter) LimitMiddleware(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		ip, _, err := net.SplitHostPort(r.RemoteAddr)
		if err != nil {
			ip = r.RemoteAddr
		}

		rl.mu.Lock()
		v, exists := rl.visitors[ip]
		if !exists {
			rl.visitors[ip] = &Visitor{LastSeen: time.Now(), Count: 1}
			rl.mu.Unlock()
			next.ServeHTTP(w, r)
			return
		}

		v.LastSeen = time.Now()
		
		// If last request was more than 1 minute ago, reset counter
		if time.Since(v.LastSeen) > 1*time.Minute {
			v.Count = 1
		} else {
			v.Count++
		}

		if v.Count > 5 {
			rl.mu.Unlock()
			w.WriteHeader(http.StatusTooManyRequests)
			w.Write([]byte("Rate limit exceeded. Max 5 requests/min."))
			return
		}
		rl.mu.Unlock()

		next.ServeHTTP(w, r)
	})
}
```

---

## 🗄️ Challenge 2: Transactional Transfer Service

### Problem Statement
Write a Go database service that transfers funds between two user bank accounts.
- The function must take a parent `context.Context` to support cancellation.
- The transfer must occur inside an SQL transaction.
- If the sender does not have sufficient funds, rollback and return `ErrInsufficientFunds`.
- Ensure connection resource safety by handling error returns correctly.

### Starter Template
```go
package db

import (
	"context"
	"database/sql"
	"errors"
)

var ErrInsufficientFunds = errors.New("insufficient funds")

type AccountService struct {
	db *sql.DB
}

func (s *AccountService) Transfer(ctx context.Context, fromID, toID int, amount float64) error {
	// TODO: Begin transaction with context
	// TODO: Check sender's balance (SELECT balance FROM accounts WHERE id = $1 FOR UPDATE)
	// TODO: Perform updates
	// TODO: Commit/Rollback
	return nil
}
```

### Reference Solution
```go
package db

import (
	"context"
	"database/sql"
	"errors"
	"fmt"
)

var ErrInsufficientFunds = errors.New("insufficient funds")

type AccountService struct {
	db *sql.DB
}

func (s *AccountService) Transfer(ctx context.Context, fromID, toID int, amount float64) error {
	// Begin transaction with context propagation
	tx, err := s.db.BeginTx(ctx, nil)
	if err != nil {
		return fmt.Errorf("failed to begin transaction: %w", err)
	}
	defer tx.Rollback() // Will roll back if function exits before tx.Commit()

	// 1. Get sender balance with Row-Level Lock (FOR UPDATE)
	var fromBalance float64
	err = tx.QueryRowContext(ctx, "SELECT balance FROM accounts WHERE id = $1 FOR UPDATE", fromID).Scan(&fromBalance)
	if err != nil {
		return fmt.Errorf("failed to fetch sender balance: %w", err)
	}

	// 2. Validate funds
	if fromBalance < amount {
		return ErrInsufficientFunds // Deferred rollback executes here
	}

	// 3. Deduct from sender
	_, err = tx.ExecContext(ctx, "UPDATE accounts SET balance = balance - $1 WHERE id = $2", amount, fromID)
	if err != nil {
		return fmt.Errorf("failed to deduct balance: %w", err)
	}

	// 4. Add to receiver
	_, err = tx.ExecContext(ctx, "UPDATE accounts SET balance = balance + $1 WHERE id = $2", amount, toID)
	if err != nil {
		return fmt.Errorf("failed to credit balance: %w", err)
	}

	// 5. Commit transaction
	if err := tx.Commit(); err != nil {
		return fmt.Errorf("failed to commit transaction: %w", err)
	}

	return nil
}
```

---

## 🧪 Challenge 3: Fuzzing a Custom Parser

### Problem Statement
Write a native Go Fuzz test for a custom parser function that takes raw bytes, parses them as comma-separated values, and maps them to a string slice. The test should find any inputs that trigger a panic.

### Target Code under Test (`parser.go`)
```go
package parser

import "strings"

func ParseCSVLine(data []byte) []string {
	s := string(data)
	if len(s) == 0 {
		return nil
	}
	// Buggy logic that might panic on custom inputs:
	parts := strings.Split(s, ",")
	if parts[0] == "#" {
		// Simulating a panic on certain structures
		panic("invalid character sequence")
	}
	return parts
}
```

### Reference Fuzz Test Solution (`parser_fuzz_test.go`)
```go
package parser

import "testing"

func FuzzParseCSVLine(f *testing.F) {
	// Add seed corpus for initial testing
	f.Add([]byte("name,age,email"))
	f.Add([]byte("hello,world"))
	f.Add([]byte(""))

	f.Fuzz(func(t *testing.T, data []byte) {
		// Recover from panic to verify if our code crashed unexpectedly
		defer func() {
			if r := recover(); r != nil {
				t.Errorf("ParseCSVLine panicked with input %q: %v", string(data), r)
			}
		}()
		
		ParseCSVLine(data)
	})
}
```
*Run this fuzz test with: `go test -fuzz=Fuzz -fuzztime=10s`.*
