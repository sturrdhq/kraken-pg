# pg

Pure-Kraken PostgreSQL wire-protocol v3.0 client supporting `SSLRequest` TLS upgrades, SCRAM-SHA-256 / MD5 / cleartext / trust authentication, parameterized `$1, $2` extended queries, transactions, typed rows, and connection pooling.

## Add to a project

```sh
kraken add github.com/sturrdhq/kraken-pg
```

## Example

```kraken
import "pg"
import { Client } from "pg"

fn main() fails str {
    let mut db = try Client.connect_url("postgres://postgres:secret@127.0.0.1:5432/mydb?sslmode=disable")
    let _ = try db.exec("CREATE TABLE IF NOT EXISTS users (id SERIAL PRIMARY KEY, name TEXT NOT NULL, age INT)")

    let _ = try db.execute(
        "INSERT INTO users (name, age) VALUES ($1, $2)",
        &[pg.text("Ada"), pg.num(36)],
    )

    let res = try db.query("SELECT id, name, age FROM users WHERE age >= $1", &[pg.num(18)])
    for row in &res.rows {
        print(row.col_int("id") else 0, row.col_str("name") else "", row.col_int("age") else 0)
    }
    db.close()
}
```

## Features

- Wire protocol v3.0 with `SSLRequest` + `std/tls` upgrade (`sslmode=disable|prefer|require`).
- Authentication: `SCRAM-SHA-256` (RFC 5802 / RFC 7677 with constant-time server verification), `MD5`, `Cleartext`, and `Trust`.
- Safe parameterized queries via the Extended Query Protocol (`Parse` + `Bind` + `Describe` + `Execute` + `Sync`) with `Param` types (`Text`, `Int`, `Float`, `Bool`, `Bytes`, `Null`).
- Full `PgError` details (`severity`, SQLSTATE `code`, `message`, `detail`, `hint`) and clean protocol recovery after SQL errors.
- `Pool` for sharing connections safely across concurrent Kraken tasks.
