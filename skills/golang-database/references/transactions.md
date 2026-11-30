# Transactions, Isolation Levels, and Locking

## Basic transaction pattern

```go
tx, err := db.BeginTxx(ctx, nil) // the engine's default isolation
if err != nil {
    return fmt.Errorf("beginning transaction: %w", err)
}
defer tx.Rollback() // no-op if already committed

// ... execute queries using tx ...

if err := tx.Commit(); err != nil {
    return fmt.Errorf("committing transaction: %w", err)
}
```

## Custom isolation level

```go
tx, err := db.BeginTxx(ctx, &sql.TxOptions{
    Isolation: sql.LevelSerializable, // strongest guarantee
})
```

| Level | Use when |
| --- | --- |
| `LevelReadCommitted` | Good for most operations |
| `LevelRepeatableRead` | Need consistent reads within a transaction |
| `LevelSerializable` | Financial operations, inventory, anything with strict consistency |

The default differs by engine: READ COMMITTED on PostgreSQL, REPEATABLE READ on MySQL and MariaDB. SQLite has a single level, serializable, so there is nothing to set.

## SELECT FOR UPDATE — prevent race conditions

PostgreSQL, MySQL and MariaDB:

```go
var balance int
err := tx.GetContext(ctx, &balance, "SELECT balance FROM accounts WHERE id = $1 FOR UPDATE", accountID)
// Row is locked until tx.Commit() or tx.Rollback()
```

Use `FOR UPDATE` when you read a value, compute something from it, and then write it back. Without the lock, concurrent transactions can read stale data.

SQLite has no `FOR UPDATE` and no row locks: one transaction writes at a time. A read-then-write transaction must take the write lock when it begins. Open the database with `_txlock=immediate` in the DSN (`modernc.org/sqlite` and `mattn/go-sqlite3` both accept it), so that `BeginTx` runs `BEGIN IMMEDIATE`. A transaction that starts as a reader and writes later fails with `SQLITE_BUSY` when another connection committed in between.

## Locking variants

| Clause | Effect |
| --- | --- |
| `FOR UPDATE` | Locks rows for write — other transactions block on same rows |
| `FOR UPDATE NOWAIT` | Same, but fails immediately instead of waiting |
| `FOR SHARE` | Locks rows for read — prevents writes but allows other reads |
