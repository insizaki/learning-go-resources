---
sidebar_position: 7
title: "Module 6: Standard Library Web"
---

# Module 6: Standard Library Web (HTTP, JSON & slog) 🔌

This module covers core standard library interfaces (`io`), JSON stream handling, the modern HTTP routing improvements introduced in Go 1.22+, custom middleware design, and structured logging (`log/slog`) based on Chapter 13 of Jon Bodner's *"Learning Go (2nd Edition)"*.

---

## 1. Core Interfaces: `io.Reader` and `io.Writer`

Go's web applications rely heavily on two simple, abstract interfaces to move bytes:

```go
type Reader interface {
	Read(p []byte) (n int, err error)
}

type Writer interface {
	Write(p []byte) (n int, err error)
}
```

* **`io.Reader`**: Represents an input source (e.g. file, incoming request body, TCP socket).
* **`io.Writer`**: Represents an output destination (e.g. file, outgoing response body, stdout).

Using these interfaces allows you to stream data efficiently in chunks, avoiding loading large files or payloads into memory all at once.

---

## 2. JSON Stream Handling

For web backend handlers, do not load the entire payload into a byte slice to unmarshal it. Instead, read directly from the request stream (`io.Reader`) using `json.Decoder`, and write to the response stream (`io.Writer`) using `json.Encoder`:

```go
type User struct {
	ID   int    `json:"id"`
	Name string `json:"name"`
}

// 1. Decoding from Request Stream (Read)
func DecodeUser(r io.Reader) (*User, error) {
	var u User
	decoder := json.NewDecoder(r)
	
	// Enforce strict check (reject JSON with unexpected fields)
	decoder.DisallowUnknownFields() 
	
	if err := decoder.Decode(&u); err != nil {
		return nil, err
	}
	return &u, nil
}

// 2. Encoding to Response Stream (Write)
func EncodeUser(w io.Writer, u *User) error {
	encoder := json.NewEncoder(w)
	return encoder.Encode(u)
}
```

---

## 3. Modern Go Routing (Go 1.22+)

Before Go 1.22, the standard library multiplexer `http.ServeMux` was extremely primitive, lacking path variables and method routing. Developers had to use third-party libraries (like Gorilla Mux or Chi).

**Go 1.22** completely overhauled `http.ServeMux` to natively support HTTP methods and wildcards.

### Establishing Router Routes
```go
func main() {
	mux := http.NewServeMux()

	// 1. Matches only GET requests to "/users"
	mux.HandleFunc("GET /users", listUsersHandler)

	// 2. Matches POST requests to "/users"
	mux.HandleFunc("POST /users", createUserHandler)

	// 3. Matches GET requests with a path parameter "{id}"
	mux.HandleFunc("GET /users/{id}", getUserHandler)

	log.Println("Server starting on :8080...")
	http.ListenAndServe(":8080", mux)
}
```

### Extracting Path and Query Parameters

#### Path Parameters
To retrieve a wildcard variable from the path:
```go
func getUserHandler(w http.ResponseWriter, r *http.Request) {
	// Extract parameter matched in the route (e.g., "/users/42")
	idStr := r.PathValue("id")
	
	w.WriteHeader(http.StatusOK)
	fmt.Fprintf(w, "User ID is: %s", idStr)
}
```

#### Query Parameters
To retrieve URL queries (e.g., `/users?limit=10`):
```go
func listUsersHandler(w http.ResponseWriter, r *http.Request) {
	query := r.URL.Query()
	limit := query.Get("limit") // Returns "10" or empty string if not provided
	
	fmt.Fprintf(w, "Query limit: %s", limit)
}
```

---

## 4. Securing Request Payloads

Always guard against Denial of Service (DoS) attacks. An attacker could send a 1GB JSON request body to consume all your server memory. Protect your routes using `http.MaxBytesReader`:

```go
func createUserHandler(w http.ResponseWriter, r *http.Request) {
	// Limit incoming body read to 1MB. 
	// If the client sends more, the reader returns an error and cuts off the connection.
	r.Body = http.MaxBytesReader(w, r.Body, 1048576)

	u, err := DecodeUser(r.Body)
	if err != nil {
		w.Header().Set("Content-Type", "application/json")
		w.WriteHeader(http.StatusBadRequest)
		json.NewEncoder(w).Encode(map[string]string{"error": "Invalid request payload"})
		return
	}
	
	// Process u...
}
```

---

## 5. Middleware Pattern

A middleware intercepts the request/response lifecycle. In the standard library, it wraps an `http.Handler` and returns a new `http.Handler`:

```go
func AuthMiddleware(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		token := r.Header.Get("Authorization")
		if token != "valid-api-token" {
			w.WriteHeader(http.StatusUnauthorized)
			w.Write([]byte("Unauthorized"))
			return // Short-circuit: do NOT execute next handler
		}
		
		// Continue execution chain
		next.ServeHTTP(w, r)
	})
}
```

---

## 6. Structured Logging with `log/slog`

Go 1.21 introduced the `log/slog` package, which provides structured, key-value logging. This is crucial for production servers where logs are ingested by indexers (like Elasticsearch or Datadog).

### Configuring a JSON Handler
```go
import "log/slog"

func init() {
	// Set default logger to output structured JSON to stdout
	logger := slog.New(slog.NewJSONHandler(os.Stdout, &slog.HandlerOptions{
		Level: slog.LevelInfo, // Set level (Debug, Info, Warn, Error)
	}))
	slog.SetDefault(logger)
}
```

### Logging with Context
```go
func ProcessOrder(orderID string, userID int) {
	// Log with dynamic attributes
	slog.Info("processing order", 
		slog.String("order_id", orderID), 
		slog.Int("user_id", userID),
	)

	if err := saveOrder(); err != nil {
		slog.Error("failed to save order", 
			slog.String("order_id", orderID), 
			slog.String("error", err.Error()),
		)
	}
}
```
Outputs JSON logs:
```json
{"time":"2026-06-17T12:00:00Z","level":"INFO","msg":"processing order","order_id":"ORD-456","user_id":99}
```
