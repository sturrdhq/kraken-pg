# pg

Pure-Kraken PostgreSQL wire-protocol v3.0 client with a simple everyday API (`pg.connect`, `pg.val`, struct decoding `query_as`, callback transactions `tx`) and full advanced features (TLS with custom CA PEM, SCRAM-SHA-256 / MD5, prepared statements, pipelined batches, savepoints, `LISTEN`/`NOTIFY`, `COPY IN`/`COPY OUT`, query cancellation, arrays, JSONB, and bounded connection pools).

## Add to a project

```sh
kraken add github.com/sturrdhq/kraken-pg
```

## Everyday example

```kraken
import "pg"

struct User {
    id: int
    name: str
    age: int
    active: bool
}

fn main() fails pg.PgError {
    let mut db = try pg.connect("postgres://postgres:secret@127.0.0.1:5432/mydb")
    let _ = try db.exec("CREATE TABLE IF NOT EXISTS users (id SERIAL PRIMARY KEY, name TEXT NOT NULL, age INT, active BOOL)")

    let _ = try db.run(
        "INSERT INTO users (name, age, active) VALUES ($1, $2, $3)",
        &[pg.val("Ada"), pg.val(36), pg.val(true)],
    )

    let users: [User] = try db.query_as(
        "SELECT id, name, age, active FROM users WHERE age >= $1",
        &[pg.val(18)],
    )
    print(users.len(), try db.int("SELECT COUNT(*) FROM users", &[]))

    try db.tx(|tx| {
        let _ = try tx.run("UPDATE users SET age = age + 1 WHERE name = $1", &[pg.val("Ada")])
    })
}
```

## Features

- **Simple front door:** `pg.connect(url)`, `pg.pool(url)`, `pg.val(any_value)`, `db.all`/`one`/`first`/`run`/`int`/`text`/`bool`, direct struct decoding (`query_as[T]`, `one_as[T]`, `find_as[T]`, `row.decode[T]`), short row getters (`row.str`/`int`/`float`/`bool`), `db.tx(|tx| ...)` with automatic commit/rollback, `pool.with_conn(|db| ...)`, and automatic closing.
- **Full PostgreSQL v3.0 protocol:** TLS (`SSLRequest` + system or custom CA PEM), `SCRAM-SHA-256` / `MD5` / `Cleartext` / `Trust`, named/auto prepared statements, pipelined `Batch`, isolation levels and savepoints, `LISTEN`/`NOTIFY`, bulk `COPY IN`/`COPY OUT`, out-of-band `CancelToken`, 1D arrays, JSON/JSONB, and bounded `Pool`.

## Good to know

- **A commit can't fail in silence.** If a command in a transaction had an error, PostgreSQL rolls everything back at the `COMMIT`. `commit()` and `tx` then give an error. A `tx` inside of a `tx` becomes a savepoint, so it can fail alone.
- **Encryption.** With `sslmode=require`, the certificate of the server is always checked. With `prefer`, which is the default, a server without encryption is accepted, but the password is never sent to it as plain text.
- **Rows share their memory.** All values of an answer stay in one piece, and are only turned into a number or a text when you ask for them. So reading values by hand with `row.int("id")` is faster than `query_as`.
- **`numeric` comes as text**, because a `float` can't hold all its digits. Write `sum(price)::float8` to get a `float`.
- **Bytes and JSON lists** need their own functions, because `pg.val` can't see what the column is: `pg.bytes(&data)` for `bytea`, and `pg.json_val` or `pg.json_str` for a list in a `json` or `jsonb` column.
- **The pool** doesn't keep a connection that is inside a transaction or listens to a channel. Settings changed with `SET` stay, so use `SET LOCAL` in a transaction. A place in the pool comes back by itself after a panic, or when a connection goes away without `release`.

## License

[MIT](LICENSE)
