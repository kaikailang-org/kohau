# kohau design

kohau is the persistence substrate of the kaikai ecosystem stack
(`kaikai → ahu → kohau → henua → manutara/hopu`). It provides DB
clients; the DDD vocabulary that consumes them lives one layer up in
henua. This document pins the design of the two surfaces kohau ships
for SQLite and the decisions behind the cell-wrapped client.

## Two surfaces, one driver

Every backend driver in kohau exposes two shapes:

1. **Low-level surface** (`kohau.sqlite`) — a one-to-one mapping to
   the backend's native API (libsqlite3 here), with typed `Db` /
   `Stmt` handles the caller opens, prepares, steps, finalizes, and
   closes by hand. Every operation carries `Ffi`. This surface is
   for scripts, fixtures, and one-shot tooling that does not need
   connection ownership.

2. **Cell-wrapped surface** (`kohau.sqlite.client`) — the ergonomic
   form that downstream layers use. A single connection lives inside
   an `ahu` cell; callers talk to it via request/reply over a typed
   mailbox and never touch a raw handle.

This split mirrors the lineage: Elixir's Postgrex (low-level) +
Ecto (high-level), Go's `database/sql` + GORM, Rust's
tokio-postgres + diesel. The low-level surface is honest about the
backend; the cell surface is honest about lifecycles and effects.

## The cell-wrapped client

### Why a cell

A database connection is a long-running stateful entity: it has a
handle that must be opened once and closed once, it can cache
prepared statements, and it can fail and need re-establishing.
That is exactly the shape an `ahu` cell models (a fiber + typed
mailbox + recursive step function over an immutable state). The
README's foundational principle — *kohau builds on ahu, not on raw
kaikai primitives* — is realised here: the connection handle
(`Option[Db]`) is the cell's state, and every operation is a
message.

### Why `with_client(path, body)` and not `connect(path) : Pid`

The shape is **forced by the type system**, not chosen for style.
kaikai's region-brand walker forbids a `Pid[Msg]` from escaping the
function scope that created it — a `Pid` is branded to the actor
scope that minted it, and returning one would let it outlive that
scope. A `connect(path) : Pid[SqlMsg]` form is rejected at compile
time:

```
error: Pid[Msg] cannot escape `connect`'s structured-concurrency scope
  = note: a `Pid[Msg]` handle is bound to the actor scope that created it
  = help: process the pid inside the scope, or pass a thunk in and a value out
```

So the connection's lifetime is a lexical scope. `with_client`
opens the connection, spawns the cell, and calls `body` with the
client pid; when `body` returns, the scope ends. This is the same
constraint that gives ahu's `with_cell` its `with_X(initial, step,
body)` shape — kohau inherits it.

### Why the FFI is sealed (and how)

The load-bearing property: callers run in `Spawn`, **not `Ffi`**. The cell-fiber is the sole code that touches libsqlite3.

This does not happen automatically. `with_cell` (ahu's
constructor) shares a single open row variable between its `step`
and `body`, so wrapping a DB client with `with_cell` naively would
leak the step's `Ffi` into the body — the opposite of the goal.
Verified empirically: `with_cell(db, sql_step, driver)` forces
`driver` to carry `Ffi` to match `sql_step`.

The fix is to **not** use `with_cell`. `with_client` hand-spawns
the cell loop with `spawn_actor` and a recursive `sql_loop`:

```kai
pub fn with_client[R, e](
  path: String,
  body: (Pid[SqlMsg]) -> R / Spawn + e
) : R / Spawn + Ffi + e = {
  let db  = sqlite.open(path)
  let pid = spawn_actor(() => sql_loop(db))   # Ffi lands HERE
  body(pid)                                    # body sees only Spawn
}
```

`sqlite.open` and the spawned `sql_loop` (which runs the
FFI-touching step) put `Ffi` in `with_client`'s **own** row. `body`'s
row is `Spawn + e` — no `Ffi`. The cell is the membrane.

### The protocol: requests carry a reply pid of another type

`Actor.send` takes its message type from the destination, so the
cell, whose mailbox is `SqlMsg`, can answer a `Pid[SqlReply]`. Each
request variant carries one, and the cell sends the bare `SqlReply`
there.

The caller does not supply that pid from its own mailbox. Each
helper spawns a one-shot fiber with an `Actor[SqlReply]` mailbox,
sends the request with that fiber's pid, receives, and returns the
reply through `await`. The caller's row is `Spawn`, whatever its
mailbox, or none: an actor whose mailbox is its own message type
(henua's repository, daystrom's archive writer) uses the client
directly. The cost is a fiber per call. The one-shot mailbox's pid
is known to the cell alone, so no stray message can land in it.

The reply payload is its **own pid-free type**, `SqlReply`
(`ExecOk` / `RowFound` / `RowAbsent` / `ScalarInt` / `SqlErr`).
This is not cosmetic: the per-operation helpers (`run_exec` etc.)
*return* a reply value to the step function, and the region-brand
walker rejects returning a type that *could* embed a `Pid` — even
when the actual variant never holds one. Splitting the reply into a
type that structurally cannot carry a pid sidesteps the rejection,
and is cleaner besides: a request needs a reply target, a reply
never does.

### Why the protocol is high-level

The mailbox is a process boundary. Exposing `prepare` / `step` /
`finalize` *across* it would send a statement handle — a raw FFI
pointer living in the cell's address space — back to the caller in
a reply: meaningless to the caller and a lifetime foot-gun. So the
cell executes **complete, atomic operations** and returns
**values**:

- `Exec` — a statement run for its effect (DDL, INSERT, DELETE,
  UPDATE, BEGIN/COMMIT, pragmas), stepped to the end with its rows
  discarded. Reply carries the rows it changed: `sqlite.changes()`
  when `sqlite.total_changes()` moved, `0` otherwise.
- `QueryRow` — a ≤1-row statement. Reply is the row's TEXT columns
  or "absent". This is the `find`-by-primary-key shape.
- `QueryRows` — a multi-row statement. Reply is every row's TEXT
  columns as `[[String]]` (empty list for no rows).
- `QueryScalar` — a single-Int-column statement (COUNT, MAX).

`QueryRows` discovers its column count at runtime via
`sqlite.column_count` (a primitive added to the low-level surface
for exactly this), so it handles `SELECT *` and explicit column
lists without the caller declaring a width. It **materialises** the
full result set before replying: the reply is one `[[String]]`, not
a stream. This is right for the bounded result sets the consumer
above kohau needs (henua's `repository.all` over a per-aggregate
table). A streaming / chunked reply over the mailbox — with the
back-pressure design that entails — is a follow-up for unbounded
scans; no fixture motivates it yet.

### Liveness under failure

Each operation prepares and finalizes its own statement. A SQL
error in one operation therefore leaves the connection usable for
the next — a failed statement does not poison the cell. This is the
liveness property that makes the cell safe to keep open across many
operations; `tests/client_errors.kai` exercises it (three failing
statements followed by a succeeding one).

## Not-goals (v1)

- **No statement cache.** An LRU `Map[String, Stmt]` in the cell
  state is the obvious optimisation, deferred until a fixture shows
  the prepare/finalize-per-call cost matters.
- **No connection pool.** One connection per cell.
- **No nested transactions / isolation modes.** `with_tx` ships
  (see below) but is single-level and deferred-`BEGIN` only;
  savepoint nesting and IMMEDIATE/EXCLUSIVE modes are follow-ups.

## The supervised client

`with_supervised_client` reopens the database when the cell faults.
SQLite is embedded, so there is no connection that drops: a busy lock
or a full disk comes back as an `Err` from the call that hit it, and
the cell lives on. What a restart covers is a fault in the cell itself,
which on `with_client` leaves every later call waiting for a reply.

### The cell does not die

A fiber learns of another's exit as a `String` on a trap-exit mailbox,
which a cell whose mailbox takes `SqlMsg` cannot receive. So the cell
is not what faults. It runs each request on a worker fiber linked to an
overseer that traps exits, and takes back the new state from the worker
or, on a fault, closes the connection and opens the file again. The pid
callers hold never changes and no request is queued behind a dead cell.
The price is two fibers per request, which `with_client` does not pay.

ahu's `restartable_cell` does not fit: it shares one row variable
between the cell's step and its driver, so the step's `Ffi` would reach
the caller's body.

### What a restart does not keep

The new connection starts empty: no cached statements, no cursors, no
per-connection settings. Cursor ids keep counting, so an old id is
unknown and never names a newer cursor.

A transaction open at the fault is rolled back with the connection.
Letting the next statements run would commit them one by one inside a
`with_tx` body that believes it is atomic, so the cell refuses every
call until the `ROLLBACK` or `COMMIT` that ends the transaction. The
rollback succeeds; the commit fails.

### The limit

A fault that follows from the request itself repeats if the caller
retries it. The restart limit bounds that: once it is spent, every call
fails with `CLIENT_GAVE_UP`. The worker is never retried by the client;
the caller decides.

## Transactions (`with_tx`)

`with_tx(c, body)` brackets `body` in `BEGIN` / `COMMIT`-or-
`ROLLBACK`. The design choices, all forced by or aligned with the
language:

- **The body returns a `Result`; the arm decides commit vs
  rollback.** kaikai has no exceptions, so the failure channel for a
  transactional body is its return value: `Err` rolls back, `Ok`
  commits. There is no hidden control flow — a body that swallows a
  failed inner op and returns `Ok` *will* commit, by the caller's
  explicit choice. This is honest in a way an exception-driven
  "rollback on throw" is not.
- **`with_tx` threads the body's `Result` out** rather than
  inventing its own success value. The commit/rollback is a side
  effect of which arm the body returned; the caller gets back
  exactly what the body produced (or a `BEGIN`/`COMMIT`-failure
  `Err`).
- **`tx` is the same pid as `c`.** SQLite transactions are
  per-connection, and the cell owns one connection, so the
  "transaction handle" is the client pid itself. It is passed as the
  body argument purely to make the scope read clearly and document
  which statements are bracketed.
- **Rollback errors do not mask the cause.** If the body returns
  `Err` and the `ROLLBACK` then fails, the body's original `Err`
  propagates — the rollback failure is swallowed because the
  original cause is the more useful signal.

`with_tx` is built on `exec` (BEGIN/COMMIT/ROLLBACK are no-row
statements), so it inherits the FFI-sealing and mailbox-free
properties of the rest of the client — no new effect surface.

## External dependencies on kaikai

- **The region-brand walker** shapes the entire public surface
  (`with_client` scope form, `SqlReply` pid-free split). These are
  not worked around; they are the contract. See
  `docs/known-regressions.md` for toolchain issues observed against
  the current kaikai release.
