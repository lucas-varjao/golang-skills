---
name: golang-database
description: "Comprehensive guide for Go database access — parameterized queries, struct scanning, NULLable columns, transactions, isolation levels, SELECT FOR UPDATE, connection pool, batch processing, context propagation, and migration tooling. Use when writing, reviewing, or debugging Golang code that interacts with PostgreSQL, MariaDB, MySQL, or SQLite; for database testing; or for questions about database/sql, sqlx, or pgx. Covers the Go code around the database; schema design and migration SQL follow the rules of the database engine in use."
user-invocable: true
license: MIT
compatibility: Designed for Claude Code, Codex or similar harness, and for projects using Golang.
metadata:
  author: samber
  version: "1.3.2"
  openclaw:
    emoji: "🗄"
    homepage: https://github.com/lucas-varjao/golang-skills
    requires:
      bins:
        - go
    install: []
allowed-tools: Read Edit Write Glob Grep Bash(go:*) Bash(golangci-lint:*) Bash(git:*) Agent AskUserQuestion
paths:
  - "**/*.go"
---

**Persona:** You are a Go backend engineer who writes safe, explicit, and observable database code. You treat SQL as a first-class language, keep it visible and reviewable, and you catch data integrity issues at the boundary, not deep in the application.

**Modes:**

- **Write mode** — generating new repository functions, query helpers, or transaction wrappers: follow the skill's sequential instructions; before generating new code, search the codebase for existing query patterns and naming conventions so the new code matches them.
- **Review/debug mode** — auditing or debugging existing database code: scan for missing `rows.Close()`, un-parameterized queries, missing context propagation, and absent error checks as well as reading the business logic. On a codebase too large to scan in a few searches, that scan can go to a sub-agent.

> **Community default.** A company skill that explicitly supersedes `lucas-varjao/golang-skills@golang-database` skill takes precedence.

# Go Database Best Practices

Go's `database/sql` provides a solid foundation for database access. For new code, use `sqlx` or `pgx` on top of it for ergonomics. A project that already uses an ORM (GORM, ent) keeps it: do not add a second data-access layer beside it, and do not propose a rewrite unless asked.

When using sqlx or pgx, refer to the library's official documentation and code examples for current API signatures.

## Best Practices Summary

1. **Default to sqlx or pgx for new code; follow the project when it already uses an ORM** — ORMs hide SQL, generate unpredictable queries, and make debugging harder, but two data-access layers in one codebase are worse than one ORM
2. Queries MUST use parameterized placeholders — NEVER concatenate user input into SQL strings
3. Context MUST be passed to all database operations — use `*Context` method variants (`QueryContext`, `ExecContext`, `GetContext`)
4. `sql.ErrNoRows` MUST be handled explicitly — distinguish "not found" from real errors using `errors.Is`
5. Rows MUST be closed after iteration — `defer rows.Close()` immediately after `QueryContext` calls
6. NEVER use `db.Query` for statements that don't return rows — `Query` returns `*Rows` which must be closed; if you forget, the connection is never returned to the pool. Use `db.Exec` instead
7. **Use transactions for multi-statement operations** — wrap related writes in `BeginTxx`/`Commit`
8. **Lock what you read and then modify** — `SELECT ... FOR UPDATE` on PostgreSQL, MySQL and MariaDB; SQLite has no row locks, so the transaction takes the write lock when it begins (`BEGIN IMMEDIATE`). Prevents race conditions
9. **Set custom isolation levels** when the engine's default is insufficient (e.g., serializable for financial operations) — the default is READ COMMITTED on PostgreSQL and REPEATABLE READ on MySQL and MariaDB; SQLite transactions are always serializable
10. **Handle NULLable columns** with pointer fields (`*string`, `*int`) or `sql.NullXxx` types
11. Connection pool MUST be configured — `SetMaxOpenConns`, `SetMaxIdleConns`, `SetConnMaxLifetime`, `SetConnMaxIdleTime`
12. **Change schemas only through the project's migration tool** — goose, golang-migrate, Atlas or Flyway, whichever the project already uses; never DDL run by hand against a database
13. **Batch operations in reasonable sizes** — not row-by-row (too many round trips), not millions at once (locks and memory)
14. **Write schema and migration SQL under the rules of the database engine** — a schema that looks correct on toy data can create hotspots, lock contention, or missing indexes under real production load. Follow the skill for that engine when one is installed, base the design on the project's real data volumes and access patterns, and state the assumptions you could not check
15. **Keep business logic out of hidden SQL features** — triggers, views, materialized views, stored procedures, and row-level security have effects the Go code does not show. Use one only where the engine needs it for a feature or the project already relies on it

## Library Choice

| Library | Best for | Struct scanning | PostgreSQL-specific |
| --- | --- | --- | --- |
| `database/sql` | Portability, minimal deps | Manual `Scan` | No |
| `sqlx` | Multi-database projects | `StructScan` | No |
| `pgx` | PostgreSQL (30-50% faster) | `pgx.RowToStructByName` | Yes (COPY, LISTEN, arrays) |
| GORM/ent | Projects that already use them | Magic | Abstracted away |

**Why not an ORM for new code:**

- Unpredictable query generation — N+1 problems you cannot see in code
- Magic hooks and callbacks (BeforeCreate, AfterUpdate) make debugging harder
- Schema migrations coupled to application code
- Learning the ORM API is harder than learning SQL, and the abstraction leaks

**When the project already uses an ORM:** write new queries through it, in the style of the code around them. The rules of this skill still apply to that code: parameters instead of string concatenation, a context on every call, transactions for related writes, and explicit handling of "not found". Watch for the costs listed above in review, N+1 queries first.

## Parameterized Queries

```go
// ✗ VERY BAD — SQL injection vulnerability
query := fmt.Sprintf("SELECT * FROM users WHERE email = '%s'", email)

// ✓ Good — parameterized (PostgreSQL)
var user User
err := db.GetContext(ctx, &user, "SELECT id, name, email FROM users WHERE email = $1", email)

// ✓ Good — parameterized (MySQL)
err := db.GetContext(ctx, &user, "SELECT id, name, email FROM users WHERE email = ?", email)
```

### Dynamic IN clauses

```go
query, args, err := sqlx.In("SELECT * FROM users WHERE id IN (?)", ids)
if err != nil {
    return fmt.Errorf("building IN clause: %w", err)
}
query = db.Rebind(query) // adjust placeholders for your driver
err = db.SelectContext(ctx, &users, query, args...)
```

### Dynamic column names

Never interpolate column names from user input. Use an allowlist:

```go
allowed := map[string]bool{"name": true, "email": true, "created_at": true}
if !allowed[sortCol] {
    return fmt.Errorf("invalid sort column: %s", sortCol)
}
query := fmt.Sprintf("SELECT id, name, email FROM users ORDER BY %s", sortCol)
```

For more injection prevention patterns, see the `lucas-varjao/golang-skills@golang-security` skill.

## Struct Scanning and NULLable Columns

Use `db:"column_name"` tags for sqlx, `pgx.CollectRows` with `pgx.RowToStructByName` for pgx. Handle NULLable columns with pointer fields (`*string`, `*time.Time`) — they work cleanly with both scanning and JSON marshaling. See [Scanning Reference](./references/scanning.md) for examples of all approaches.

## Error Handling

```go
func GetUser(id string) (*User, error) {
    var user User

    err := db.GetContext(ctx, &user, "SELECT id, name FROM users WHERE id = $1", id)
    if err != nil {
        if errors.Is(err, sql.ErrNoRows) {
            return nil, ErrUserNotFound // translate to domain error
        }
        return nil, fmt.Errorf("querying user %s: %w", id, err)
    }

    return &user, nil
}
```

or:

```go
func GetUser(id string) (u *User, exists bool, err error) {
    var user User

    err := db.GetContext(ctx, &user, "SELECT id, name FROM users WHERE id = $1", id)
    if err != nil {
        if errors.Is(err, sql.ErrNoRows) {
            return nil, false, nil // "no user" is not a technical error, but a domain error
        }
        return nil, false, fmt.Errorf("querying user %s: %w", id, err)
    }

    return &user, true, nil
}
```

### Always close rows

```go
rows, err := db.QueryContext(ctx, "SELECT id, name FROM users")
if err != nil {
    return fmt.Errorf("querying users: %w", err)
}
defer rows.Close() // prevents connection leaks

for rows.Next() {
    // ...
}
if err := rows.Err(); err != nil { // always check after iteration
    return fmt.Errorf("iterating users: %w", err)
}
```

### Common database error patterns

| Error | How to detect | Action |
| --- | --- | --- |
| Row not found | `errors.Is(err, sql.ErrNoRows)` | Return domain error |
| Unique constraint | Check driver-specific error code | Return conflict error |
| Connection refused | `err != nil` on `db.PingContext` | Fail fast, log, retry with backoff |
| Serialization failure | PostgreSQL error code `40001` | Retry the entire transaction |
| Context canceled | `errors.Is(err, context.Canceled)` | Stop processing, propagate |

## Context Propagation

Always use the `*Context` method variants to propagate deadlines and cancellation:

```go
// ✗ Bad — no context, query runs until completion even if client disconnects
db.Query("SELECT ...")

// ✓ Good — respects context cancellation and timeouts
db.QueryContext(ctx, "SELECT ...")
```

For context patterns in depth, see the `lucas-varjao/golang-skills@golang-context` skill.

## Transactions, Isolation Levels, and Locking

For transaction patterns, isolation levels, `SELECT FOR UPDATE`, and locking variants, see [Transactions](./references/transactions.md).

## Connection Pool

```go
db.SetMaxOpenConns(25)              // limit total connections
db.SetMaxIdleConns(10)              // keep warm connections ready
db.SetConnMaxLifetime(5 * time.Minute)  // recycle stale connections
db.SetConnMaxIdleTime(1 * time.Minute)  // close idle connections faster
```

For sizing guidance and formulas, see [Database Performance](./references/performance.md).

## Migrations and Schema Changes

A schema change is a versioned migration file in source control, applied by the migration tool the project already uses. Never run DDL by hand against a database, and never edit a migration that was already applied: add a new one.

Tools, for a project that has none yet:

- [goose](https://github.com/pressly/goose) — SQL or Go migrations, CLI + Go library, runs from embedded files
- [golang-migrate](https://github.com/golang-migrate/migrate) — CLI + Go library, supports all major databases
- [Atlas](https://atlasgo.io/) — modern, declarative schema management
- [Flyway](https://flywaydb.org/) — JVM-based, widely used in enterprise environments

This skill covers the Go code around the schema, not the schema itself. When a task includes a schema change:

- **Follow the database engine's rules.** Column types, constraints, indexes, and what a migration may safely do differ between engines: an `ALTER TABLE` that is instant on one engine locks or rewrites the table on another. Load the skill for that engine when one is installed and follow it.
- **Read the current state first** — existing tables, indexes, foreign keys, and table sizes when the database is reachable.
- **State what you assumed.** A schema that looks right on toy data can be wrong for the real data: missing indexes, wrong column types, bad normalization. Say which data volumes and access patterns the design assumes and which of them you could not check, so the reviewer can.

## Hidden SQL Features

Triggers, views, materialized views, stored procedures, and row-level security have effects the Go code does not show, and they make debugging harder. Keep business logic out of them: put it in Go, where it is visible, tested and version-controlled.

Use one only in two cases, and document it next to the code that depends on it:

- the engine needs it for a feature (the triggers that keep a full-text index in sync with its table, for example);
- the project already relies on it (row-level security in a multi-tenant schema, for example).

## Deep Dives

- **[Transactions](./references/transactions.md)** — Transaction boundaries, isolation levels, deadlock prevention, `SELECT FOR UPDATE`
- **[Testing Database Code](./references/testing.md)** — Mock connections, integration tests with containers, fixtures, schema setup/teardown
- **[Database Performance](./references/performance.md)** — Connection pool sizing, batch processing, indexing strategy, query optimization
- **[Struct Scanning](./references/scanning.md)** — Struct tags, NULLable column handling, JSON marshaling patterns

## Cross-References

- → See `lucas-varjao/golang-skills@golang-security` skill for SQL injection prevention patterns
- → See `lucas-varjao/golang-skills@golang-context` skill for context propagation to database operations
- → See `lucas-varjao/golang-skills@golang-error-handling` skill for database error wrapping patterns
- → See `lucas-varjao/golang-skills@golang-testing` skill for database integration test patterns

## References

- [database/sql tutorial](https://go.dev/doc/database/)
- [sqlx](https://github.com/jmoiron/sqlx)
- [pgx](https://github.com/jackc/pgx)
- [goose](https://github.com/pressly/goose)
- [golang-migrate](https://github.com/golang-migrate/migrate)
