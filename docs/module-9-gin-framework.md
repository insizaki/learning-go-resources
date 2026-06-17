---
sidebar_position: 10
title: "Module 9: Gin Web Framework"
---

# Module 9: The Gin Web Framework ⚡

While Go's standard library `net/http` router is powerful for basic API setups, large-scale microservices benefit from production conveniences like route grouping, parameter binding, auto-validations, and simple middleware chaining. 

**Gin** is a high-performance HTTP web framework written in Go, featuring performance up to 40 times faster than Martini due to a custom Radix-tree-based router.

---

## 1. Installation & Basic Router Setup

To install Gin in your module:

```bash
go get -u github.com/gin-gonic/gin
```

### Writing a Basic Server
```go
package main

import (
	"net/http"
	"github.com/gin-gonic/gin"
)

func main() {
	// Default initializes a router with Logger and Recovery (crash-prevention) middlewares pre-configured
	r := gin.Default()

	r.GET("/ping", func(c *gin.Context) {
		// c.JSON serializes a struct or map into JSON response bytes
		c.JSON(http.StatusOK, gin.H{
			"message": "pong",
		})
	})

	r.Run(":8080") // listens and serves on port 8080
}
```
*Note: `gin.H` is a utility alias for `map[string]interface{}`.*

---

## 2. Route Grouping

Route grouping allows you to share common prefixes, API versions, and middlewares without repeating code:

```go
func main() {
	r := gin.Default()

	// Version 1 API Group
	v1 := r.Group("/api/v1")
	{
		v1.GET("/books", listBooks)
		v1.GET("/books/:id", getBook)
		
		// Admin sub-group with custom authentication middleware
		admin := v1.Group("/admin")
		admin.Use(AuthMiddleware()) // Applied only to route endpoints inside this block
		{
			admin.POST("/books", createBook)
			admin.DELETE("/books/:id", deleteBook)
		}
	}
	r.Run()
}
```

---

## 3. Retrieving Request Parameters

### A. Path Parameters (`:id`)
Matches wildcards in the route path (e.g. `/books/:id`):

```go
func getBook(c *gin.Context) {
	// Extract parameter from path
	id := c.Param("id") // Returns "42" for "/books/42"
	c.JSON(http.StatusOK, gin.H{"book_id": id})
}
```

### B. Query Parameters (`?key=value`)
Matches URL query parameters:

```go
func listBooks(c *gin.Context) {
	// Query returns key value, or empty string if not present
	author := c.Query("author")
	
	// DefaultQuery returns a default value if key is empty
	limit := c.DefaultQuery("limit", "10")

	c.JSON(http.StatusOK, gin.H{
		"author": author,
		"limit":  limit,
	})
}
```

---

## 4. Request Binding & Declarative Validation

Gin simplifies JSON body parsing and validation using **Struct Tags**. It integrates the standard `go-playground/validator` package to enforce rules declaratively.

### Step 1. Define Request Struct
```go
type CreateBookInput struct {
	// binding:"required" ensures key is present and non-empty in request JSON
	Title  string  `json:"title" binding:"required,min=2,max=100"`
	Author string  `json:"author" binding:"required"`
	Price  float64 `json:"price" binding:"required,gt=0"` // price must be greater than 0
	ISBN   string  `json:"isbn" binding:"required,len=13"` // isbn must be exactly 13 chars
}
```

### Step 2. Bind and Validate in Handler
```go
func createBook(c *gin.Context) {
	var input CreateBookInput
	
	// ShouldBindJSON reads request body, parses JSON, and runs validations
	if err := c.ShouldBindJSON(&input); err != nil {
		// Returns validation failures details (e.g., which field failed)
		c.JSON(http.StatusBadRequest, gin.H{
			"error":   "Validation failed",
			"details": err.Error(),
		})
		return
	}

	// Payload is successfully validated! Store to database...
	c.JSON(http.StatusCreated, gin.H{"data": input})
}
```

---

## 5. Custom Middleware Design

A middleware is simply a function that returns a `gin.HandlerFunc`. Middleware controls execution flow using two functions:
1. **`c.Next()`**: Suspends the current middleware, runs downstream handlers/controllers, and then resumes executing the rest of this middleware.
2. **`c.Abort()`**: Stops subsequent handlers and middlewares from executing. Used for security filters.

### Authentication Middleware Example
```go
func AuthMiddleware() gin.HandlerFunc {
	return func(c *gin.Context) {
		token := c.GetHeader("Authorization")

		if token != "Bearer my-secret-token" {
			c.JSON(http.StatusUnauthorized, gin.H{"error": "Unauthorized API token"})
			c.Abort() // Halt the execution chain!
			return
		}

		// Store variables inside the context for downstream handlers to read
		c.Set("currentUserID", 99)

		c.Next() // Continue execution of next handler
	}
}
```

### Reading Values in Controllers
```go
func getSecretData(c *gin.Context) {
	// Retrieve stored variable from context
	userID, exists := c.Get("currentUserID")
	if !exists {
		c.JSON(http.StatusInternalServerError, gin.H{"error": "Context key not found"})
		return
	}
	
	c.JSON(http.StatusOK, gin.H{"user_id": userID})
}
```

---

## 6. Directory Structure: Clean Architectures

A standard production structure for a Gin backend separates concerns into layers (Handlers, Services, Repositories):

```text
my-gin-app/
├── cmd/
│   └── api/
│       └── main.go         # App entrypoint (initializes DB, Router)
├── internal/
│   ├── auth/              # Auth flow
│   ├── bookstore/         # Bookstore feature package
│   │   ├── handler.go     # Gin HTTP controllers/binding
│   │   ├── service.go     # Business logic layer
│   │   ├── repository.go  # Database SQL query layer
│   │   └── model.go       # Data schemas and structs
│   └── database/          # Connection pool initialization
└── pkg/
    └── utils/             # Helper libraries (hashing, configurations)
```

By packaging domains (like `bookstore`) with their own Handlers, Services, and Repositories, the codebase remains modular, easy to maintain, and highly testable.
