<p align="center">
  <img src="https://raw.githubusercontent.com/uranest/core/main/assets/logo.png" width="110" alt="Ura">
</p>

<h1 align="center">postgres</h1>

<p align="center">
  libpq for <a href="https://github.com/uranest/ura">ura</a>.<br>
  App code should use <a href="https://github.com/uranest/db"><code>@/db</code></a>; this package is the driver.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-0.0.1-2F74E8" alt="version 0.0.1">
  <img src="https://img.shields.io/badge/links-pq-555" alt="links pq">
</p>

---

## Use

```ura
use "@/core"
use "@/postgres"

fn main() i32:
    login Postgres::Login = Postgres::Login::new("127.0.0.1", 5432)
    login.account = Postgres::User::new("ura", "", "ura")
    login.name = "ura"
    db Postgres = match Postgres::open(login):
                  case fail(why):
                      io::fatal(why)
                      return 1
                  case ok(got): got

    match db.exec("create table t(id integer, name text)"):
        case fail(e):
            io::err(e.chars())
            return 1

    match db.query("select id, name from t"):
        case fail(e):
            io::err(e.chars())
            return 1
        case ok(rows):
            for row in rows:
                io::out($"{row[0]} {row[1]}\n")

    match db.close():
        case fail(e):
            io::err(e.chars())
            return 1
    return 0
```

## API

| Call | Result |
|---|---|
| `Postgres::User::new(name, role, password)` | account for login and `addUser` |
| `Postgres::Login::new(host, port)` | login for that host and port |
| `login.read(url)` | `Status`; fills host, port, account, and database from the URL |
| `Postgres::open(login)` | `Promise<Postgres>`; `login.account` is the user, `login.name` is the database |
| `db.addUser(user)` | `Status`; creates the role and grants `user.role` when it is set |
| `db.addDatabase(name)` | `Status`; creates the database when it is missing |
| `db.exec(sql)` | `Status` |
| `db.execParams(sql, args)` | `Status`; `$1`, `$2` placeholders |
| `db.query(sql)` | `Promise<Rows>` |
| `db.queryParams(sql, args)` | `Promise<Rows>`; `$1`, `$2` placeholders |
| `db.changes()` | `i32` |
| `db.listen(channel)` / `db.unlisten(channel)` | `Status`; `LISTEN` and `UNLISTEN` |
| `db.notify(channel, payload)` | `Status`; `pg_notify` |
| `db.notice()` | `Promise<Maybe<Postgres::Notice>>`; next waiting notice, or none |
| `db.close()` | `Status` |

Cell text uses the Postgres byte length, so a value is not cut at the first zero byte.

## Native library

```
make          # install libpq if it is missing, any OS and arch
make check
```

`ura install` installs the Ura package. The C library is installed by `make` in that package folder. If the C library is missing, the package prints the full folder path and the command to copy: `make -C` followed by that path.

`make` writes the shared library into `./native`. Point `URA_LIBC` at that folder when it is not on the system path.

## Used by

This library stays in [uranest](https://github.com/uranest). These apps use it:

No demo app in this tree uses it yet.

## Ura

- Compiler: [uranest/ura](https://github.com/uranest/ura)
- Site: [uranest.github.io/website](https://uranest.github.io/website)
- Repos: [github.com/uranest](https://github.com/uranest)
