# pg

Pure-Kraken PostgreSQL wire-protocol v3.0 client with TLS (`SSLRequest` + custom CA PEM), SCRAM-SHA-256 / MD5 / cleartext / trust authentication, prepared statements, pipelined batches, transactions with savepoints and isolation levels, `LISTEN`/`NOTIFY`, `COPY IN`/`COPY OUT`, out-of-band query cancellation, typed arrays/JSONB, and bounded connection pooling.

## Add to a project

```sh
kraken add github.com/sturrdhq/kraken-pg
```

## Example

```kraken
import "pg"
import { Batch, Client, IsolationLevel, TxOptions } from "pg"

fn main() fails str {
    let mut db = try Client.connect_url("postgres://postgres:secret@127.0.0.1:5432/mydb?sslmode=prefer")
    let _ = try db.exec("CREATE TABLE IF NOT EXISTS users (id SERIAL PRIMARY KEY, name TEXT NOT NULL, tags TEXT[])")

    let stmt = try db.prepare("insert_user", "INSERT INTO users (name, tags) VALUES ($1, $2) RETURNING id")
    let res = try db.query_prepared(&stmt, &[pg.text("Ada"), pg.text_array(&[str("admin"), str("founder")])])
    print("inserted id:", res.rows[0].col_int("id") else 0)
    try db.deallocate(&stmt)

    let mut batch = Batch.new()
    batch.query("SELECT $1::int + $2::int AS sum", &[pg.num(20), pg.num(22)])
    batch.query("SELECT COUNT(*) AS n FROM users", &[])
    let results = try db.exec_batch(&batch)
    print("sum:", results[0].rows[0].col_int("sum") else 0)

    try db.begin_with(&TxOptions.new().with_isolation(IsolationLevel.Serializable))
    try db.savepoint("sp1")
    try db.rollback_to("sp1")
    try db.commit()

    db.close()
}
```

## Features

- Wire protocol v3.0 over plain TCP or `SSLRequest` TLS (`sslmode=disable|prefer|require`, system CA or custom `Config.with_ca_pem`).
- Authentication: `SCRAM-SHA-256` (RFC 5802 / RFC 7677), `MD5`, `Cleartext`, and `Trust`.
- Prepared statements (`prepare`, `prepare_auto`, `query_prepared`, `execute_prepared`, `deallocate`) with parameter OID and column metadata.
- Pipelined batch queries (`Batch` + `exec_batch`) sending multiple statements in one network round-trip.
- Transactions with `TxOptions` (`IsolationLevel`, `read_only`, `deferrable`) and savepoints (`savepoint`, `release_savepoint`, `rollback_to`).
- Asynchronous `LISTEN` / `NOTIFY` (`listen`, `unlisten`, `notify`, `poll_notifications`, `wait_notification`).
- Bulk `COPY IN` and `COPY OUT` (`copy_in`, `copy_out`).
- Out-of-band query cancellation (`CancelToken.cancel`).
- Typed `Param` and `Row` decoding for scalars, `BYTEA`, `JSON`/`JSONB`, and 1D PostgreSQL arrays (`INT[]`, `TEXT[]`, `BOOL[]`, nullable elements), plus `OID_*` constants and full `PgError` SQLSTATE / constraint / table metadata.
- Bounded `Pool` with `PoolConfig` (`max_idle`, `max_open`, `acquire_timeout_ms`, `health_check`), `PoolStats`, and `close_all`.
