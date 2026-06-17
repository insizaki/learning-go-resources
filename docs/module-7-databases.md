---
sidebar_position: 8
title: "Module 7: SQL & Databases"
---

# Module 7: SQL & Relational Databases in Go 🗄️

This module covers database connection pooling, parameterized queries, transaction lifecycle management, and migration versioning, utilizing the standard `database/sql` package and PostgreSQL `pgx` driver.

---

## 1. The `database/sql` Architecture

Go provides a clean separation of concerns for SQL database integration:
1. **`database/sql` (Standard Library)**: Outlines standard data types, pools, and operations interface. It is driver-independent.
2. **Database Driver (Third-party)**: A driver translates the standard library calls into database-specific socket protocols.

For PostgreSQL, the industry standard driver is **`pgx`**. We register it via a blank import to initialize its standard driver interface:

```go
import (
	"database/sql"
	_ "github.com/jackc/pgx/v5/stdlib" // Registers "pgx" as a database/sql driver
)
```

---

## 2. Establishing Connections & Pool Configurations

Calling `sql.Open` only validates the data source name (DSN) format; it does **not** establish a network connection. You must call `db.Ping()` to verify connection credentials.

```go
func InitDB(dsn string) (*sql.DB, error) {
	db, err := sql.Open("pgx", dsn)
	if err != nil {
		return nil, fmt.Errorf("open failed: %w", err)
	}

	// Verify database connection is active
	if err := db.Ping(); err != nil {
		db.Close()
		return nil, fmt.Errorf("ping failed: %w", err)
	}

	// ----------------------------------------------------
	// CONNECTION POOL TUNING (Critical for Production)
	// ----------------------------------------------------
	
	// Max number of open connections to the database. 
	// Too high exhausts database resources; too low throttles API concurrency.
	db.SetMaxOpenConns(25)

	// Max number of idle connections kept in the pool. 
	// Keeping this equal to MaxOpenConns avoids constantly closing/reopening connections.
	db.SetMaxIdleConns(25)

	// Max idle time a connection can live in the pool before being closed.
	db.SetConnMaxIdleTime(10 * time.Minute)

	// Max lifetime of a single connection. Helps recycle connections to reclaim database resources.
	db.SetConnMaxLifetime(1 * Hour)

	return db, nil
}
```

---

## 3. Querying vs Mutating

Go divides database interactions into two categories:

### A. Read Queries (`Query` / `QueryRow`)
Use `Query` when expecting multiple rows, and `QueryRow` when expecting exactly one row.

> [!WARNING]
> You **MUST** defer `rows.Close()` immediately after checking for query errors. Failing to close the rows returns the connection to the pool, resulting in connection pool exhaustion and API freeze.

```go
type User struct {
	ID    int
	Email string
}

func GetUsers(db *sql.DB) ([]User, error) {
	rows, err := db.Query("SELECT id, email FROM users")
	if err != nil {
		return nil, err
	}
	defer rows.Close() // MANDATORY! Prevents connection leak.

	var users []User
	for rows.Next() {
		var u User
		if err := rows.Scan(&u.ID, &u.Email); err != nil {
			return nil, err
		}
		users = append(users, u)
	}

	// Check for errors encountered during iteration
	if err := rows.Err(); err != nil {
		return nil, err
	}
	return users, nil
}
```

#### Querying a Single Row
```go
func GetUser(db *sql.DB, id int) (*User, error) {
	var u User
	err := db.QueryRow("SELECT id, email FROM users WHERE id = $1", id).Scan(&u.ID, &u.Email)
	if err == sql.ErrNoRows {
		return nil, nil // Return nil with no error if user doesn't exist
	} else if err != nil {
		return nil, err
	}
	return &u, nil
}
```

### B. State Mutations (`Exec`)
Use `Exec` for `INSERT`, `UPDATE`, or `DELETE` commands where no rows are returned. It returns an `sql.Result` containing the number of rows affected.

```go
func UpdateEmail(db *sql.DB, id int, email string) (int64, error) {
	res, err := db.Exec("UPDATE users SET email = $2 WHERE id = $1", id, email)
	if err != nil {
		return 0, err
	}
	
	rowsAffected, err := res.RowsAffected()
	if err != nil {
		return 0, err
	}
	return rowsAffected, nil
}
```

---

## 4. Parameterized Queries

To protect against **SQL Injection** attacks, **never** build SQL strings via concatenation.
Always pass parameters as separate arguments:

* Go drivers translate parameters into database binary protocols safely.
* In PostgreSQL, parameter placeholders are `$1`, `$2`, `$3`, etc.

```go
// VULNERABLE:
db.Query(fmt.Sprintf("SELECT * FROM users WHERE email = '%s'", inputEmail))

// SECURE:
db.Query("SELECT * FROM users WHERE email = $1", inputEmail)
```

---

## 5. Database Transactions

A database transaction (`sql.Tx`) guarantees atomicity: either all operations succeed, or none are applied.

### Idiomatic Transaction Flow
Always defer a `Rollback()` call. If `Commit()` succeeds, the deferred rollback becomes a harmless no-op.

```go
func TransferFunds(db *sql.DB, fromID, toID int, amount float64) error {
	tx, err := db.Begin()
	if err != nil {
		return err
	}
	defer tx.Rollback() // Defers rollback. Safe if commit is reached.

	// 1. Deduct funds
	_, err = tx.Exec("UPDATE accounts SET balance = balance - $1 WHERE id = $2", amount, fromID)
	if err != nil {
		return err // Triggers deferred rollback
	}

	// 2. Add funds
	_, err = tx.Exec("UPDATE accounts SET balance = balance + $1 WHERE id = $2", amount, toID)
	if err != nil {
		return err // Triggers deferred rollback
	}

	// 3. Commit
	if err := tx.Commit(); err != nil {
		return err
	}
	return nil
}
```

---

## 6. Database Schema Migrations

In production, you should never run raw `CREATE TABLE` scripts manually. Instead, use a migration tool like **`golang-migrate`** to manage versioned SQL schema changes.

Migrations exist in directories as pairs of files:
- `000001_init_schema.up.sql`: Adds tables, indexes, or updates columns.
- `000001_init_schema.down.sql`: Reverses the additions made in the `up` migration.

### Example UP Migration
```sql
CREATE TABLE IF NOT EXISTS users (
    id SERIAL PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);
```

### Example DOWN Migration
```sql
DROP TABLE IF EXISTS users;
```
Migrations are typically run during CI/CD deploy steps or programmatically at application startup.
