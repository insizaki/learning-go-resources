---
sidebar_position: 13
title: "Capstone Project"
---

# Capstone Project: Bookstore API 🏗️

The Capstone Project represents the final integration step for validating your Go backend engineering training. You will build a production-grade, secure, and tested bookstore REST API using PostgreSQL and the Gin framework.

---

## 📋 Project Requirements

You must implement a backend service that supports:
1. **User Authentication**: Secure user registration, password hashing (`bcrypt`), and JWT token generation.
2. **Book Inventory Management**: CRUD operations on book items, restricted by user roles (Customers vs. Admins).
3. **Database Integration**: PostgreSQL persistence using the native `pgx` driver and structured connection pool.
4. **Structured Logging**: Request metrics logged to standard output as JSON structures using `log/slog`.
5. **Testing Suite**: Unit testing handlers and integration testing database connections.

---

## 🗄️ Database Schema & Migrations

Use `golang-migrate` to configure the database schema versioning. Define two tables:

### 1. `users` Table
- `id`: UUID or Auto-increment Serial (Primary Key).
- `username`: Unique username (String).
- `email`: Unique email (String).
- `password_hash`: Hashed password (String).
- `role`: Role of the user, either `"customer"` or `"admin"`.
- `created_at`: Timestamp with timezone.

### 2. `books` Table
- `id`: UUID or Auto-increment Serial (Primary Key).
- `title`: Book title (String).
- `author`: Author name (String).
- `isbn`: Unique 13-character ISBN code (String).
- `price`: Double-precision decimal (float64).
- `stock`: Current quantity in stock (Integer).
- `created_at`: Timestamp with timezone.

---

## 🔌 API Route Specification

Your router must expose the following routes under the `/api/v1` namespace:

| Method | Endpoint | Access Level | Description |
| :--- | :--- | :--- | :--- |
| **`POST`** | `/auth/register` | Public | Register new user account. Hashes password with bcrypt. Defaults role to `"customer"`. |
| **`POST`** | `/auth/login` | Public | Authenticates credentials and returns a signed JWT token valid for 24 hours. |
| **`GET`** | `/books` | Public | Lists all books. Supports query filters `author` and `limit` (default: 10). |
| **`GET`** | `/books/:id` | Public | Retrieves detailed information of a single book by ID. |
| **`POST`** | `/books` | Admin Only | Add a new book item. Validates input schema. |
| **`PUT`** | `/books/:id` | Admin Only | Edit pricing or stock information of an existing book. |
| **`DELETE`** | `/books/:id` | Admin Only | Delete a book item from the inventory. |

---

## ⚡ Custom Middlewares

You must design two middlewares and register them in your Gin engine:

### 1. Auth Middleware (`AuthMiddleware()`)
- Extracts the token from the request header: `Authorization: Bearer <token>`.
- Parses and validates the JWT claims.
- Returns `401 Unauthorized` if the token is invalid or missing.
- Sets the verified user ID and role in the Gin context: `c.Set("userID", claims.UserID)` and `c.Set("userRole", claims.Role)`.

### 2. Logger Middleware (`LoggerMiddleware()`)
- Intercepts the request and captures: HTTP method, path, client IP, response status code, and duration.
- Logs these attributes as JSON using the standard library `log/slog` package.

---

## 🏗️ Project Layout

Organize your codebase according to idiomatic Go project structures:

```text
bookstore-api/
├── cmd/
│   └── api/
│       └── main.go         # App entrypoint (initializes config, db pool, and router)
├── internal/
│   ├── auth/              # Auth handlers, JWT token generator, and database queries
│   │   ├── handler.go
│   │   ├── model.go
│   │   └── repository.go
│   ├── bookstore/         # Book handler, service validations, and repository queries
│   │   ├── handler.go
│   │   ├── model.go
│   │   └── repository.go
│   └── database/          # pgx pool initialization and ping checks
├── pkg/
│   └── middleware/        # Global Gin middlewares (Auth, Logger)
├── db/
│   └── migrations/        # SQL migration files (.up.sql / .down.sql)
├── go.mod
├── go.sum
└── README.md
```

---

## 📊 Grading Rubric (100 Points)

| Category | Points | Criteria |
| :--- | :--- | :--- |
| **API correctness** | **30 Points** | All routes are correctly mapped, validate input payload structures, return appropriate REST status codes (200, 201, 400, 401, 403, 404), and match responses. |
| **Database Persistence** | **20 Points** | Clean SQL query structure using pgx, parameterized queries, and transactional updates where appropriate. Migrations run cleanly. |
| **Security & JWT** | **20 Points** | Authentication middleware functions correctly. Password hashing utilizes bcrypt. Admin-only endpoints are properly blocked for Customer roles. |
| **Code Layout & Idioms** | **15 Points** | Proper directory structure. Standard error wrapping (`fmt.Errorf("...: %w", err)`) and context propagation. No goroutine or connection leaks. |
| **Testing Suite** | **15 Points** | Handlers are tested using `httptest` (at least 80% coverage on core auth/book controllers). Includes at least one database integration test. |
