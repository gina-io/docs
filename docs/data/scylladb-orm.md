---
displayed_sidebar: dataSidebar
title: ScyllaDB / Cassandra ORM for Node.js
sidebar_label: ScyllaDB ORM
sidebar_position: 3
description: Gina provides a ScyllaDB / Cassandra Node.js ORM via cassandra-driver — entity classes with CQL prepared statements, @param type casting, LWT [applied] handling, and a session store using CQL USING TTL.
level: intermediate
prereqs:
  - '[Models](/guides/models)'
  - '[Connectors reference](/reference/connectors)'
  - '[cassandra-driver documentation](https://docs.datastax.com/en/developer/nodejs-driver/latest/)'
keywords:
  - scylladb node.js
  - cassandra node.js orm
  - cql prepared statements
  - cassandra-driver
  - scylladb session store
  - cql using ttl
  - lightweight transactions
  - node.js wide column store
---

# ScyllaDB / Cassandra ORM for Node.js

ScyllaDB and Apache Cassandra are wide-column stores that share the same wire
protocol (CQL — Cassandra Query Language). Gina's `scylladb` connector wraps
the official `cassandra-driver` (Apache Software Foundation) so you can write
entity classes with CQL files, the same way you'd write SQL files for MySQL or
PostgreSQL.

- **Entities** — JavaScript classes that map to CQL tables, with generated CRUD
  methods and the standard `EventEmitter` / `.onComplete()` shim
- **CQL files** — prepared statements stored as `.sql` files alongside entity code
- **Type-safe parameters** — `@param` annotations cast inputs to the right CQL type
  (uuid, timestamp, bigint, list, map, etc.)
- **LWT support** — lightweight transactions (`IF NOT EXISTS`, `IF version = ?`)
  return `[applied]` boolean for `@return {boolean}` annotations
- **Session store** — express-session-compatible store using CQL `USING TTL` for
  automatic expiry

---

## Driver choice — token-aware vs shard-aware

The Node.js ecosystem has **no** first-party shard-aware ScyllaDB driver. ScyllaDB
publishes shard-aware drivers for Python, Java, Go, and Rust, but on Node.js they
recommend `cassandra-driver`, the upstream Apache project.

`cassandra-driver` provides **token-aware routing**: the client knows which node
owns each partition and routes the request directly. This is sufficient for most
workloads. **Shard-aware routing** — additionally routing to the specific shard
(thread) on each node — gives a 30–50% latency reduction in tight inner loops but
is only available in the non-Node.js drivers.

If shard-aware latency is critical for a specific high-throughput path, run that
path via a separate Python / Java / Go / Rust service.

:::caution Node 20 required

`cassandra-driver@>=4.0.0` requires Node `>=20`. If your project runs on Node
16-19, upgrade Node before adopting the connector.

:::

---

## Installation

```bash
npm install cassandra-driver
```

The driver is loaded from your project's `node_modules` at runtime — Gina has
zero hard dependency on it.

---

## Architecture

```mermaid
flowchart TD
    subgraph Bundle["Bundle Process"]
        C[Controller] -->|"entity.find()"| E[Entity<br/>EventEmitter]
        E -->|"prepared CQL"| CN[ScyllaDB Connector]
        CN -->|"client.execute"| CD[cassandra-driver<br/>token-aware routing]
        CD -->|"CQL native protocol"| SC[(ScyllaDB / Cassandra<br/>Cluster)]
    end

    subgraph DevMode["Dev Mode"]
        CN -->|"push _queryEntry"| QI[Query Instrumentation]
        QI --> INS[Inspector<br/>Query Tab]
    end

    style Bundle fill:#1a1a2e,stroke:#f2af0d
    style DevMode fill:#2a2a3e,stroke:#4caf50
```

---

## Connector config (connectors.json)

```json
{
  "primary": {
    "connector": "scylladb",
    "contactPoints": ["127.0.0.1:9042"],
    "localDataCenter": "datacenter1",
    "keyspace": "mykeyspace",
    "credentials": { "username": "cassandra", "password": "${secret:SCYLLA_PASSWORD}" }
  }
}
```

Connection options:

| Option | Default | Notes |
|---|---|---|
| `contactPoints` | `["127.0.0.1:9042"]` | Array of `host:port` strings, comma-separated string, or a `host`+`port` pair |
| `localDataCenter` | `"datacenter1"` | Required by cassandra-driver 4.x for token-aware routing |
| `keyspace` | (required) | Falls back to `database` for parity with other connectors |
| `credentials` | (none) | `{ username, password }` — wraps in `PlainTextAuthProvider` |
| `ssl` | (none) | Object passed through to cassandra-driver as `sslOptions` |
| `readyTimeout` | `50000` | How long, in milliseconds, the bundle keeps trying to connect at boot while the server is not up yet. See [When the server is not up yet](#when-the-server-is-not-up-yet) |

You can also use `connector:add` to write the entry:

```bash
gina connector:add primary @myproject \
    --connector=scylladb \
    --driver-version='>=4.0.0'
```

### When the server is not up yet

A bundle often starts before its database: after a host restart, or in a compose file. At boot,
Gina tries the connection again until a node answers, with pauses that grow from 0.5 to
5 seconds and one warning in the log per failed attempt. When `readyTimeout` is spent, it logs the
last error and the bundle exits.

A failure that another attempt cannot fix is reported at once: a refused password, an unknown keyspace.

Two limits to know:

- A wrong `host` or `port` looks the same as a server that is not up yet, so it is reported only
  when `readyTimeout` is spent. Lower it to fail faster.
- `gina bundle:start` ends a bundle that is not ready after about 64 seconds, so a `readyTimeout`
  at or above that has no effect there.

This covers the boot only. A query that fails later, during an outage, still returns its error to
your code.

---

## Defining an entity

Entities live under `bundle/models/<keyspace>/entities/`. An entry that also sets
`database` reads its whole model tree, entities and CQL, from `bundle/models/<database>/`
instead, and still connects to `keyspace`. The class extends the gina `Entity`
super-class via `inherits`:

```javascript
// bundle/models/mykeyspace/entities/user.js
var lib    = require('gina').lib;
var Entity = lib.entities.Entity;

function User(conn, caller) {
    Entity.call(this, conn, caller);
}

module.exports = User;
```

CQL methods are attached automatically from `bundle/models/<keyspace>/cql/User/*.sql`:

```text
bundle/models/mykeyspace/
├── entities/
│   └── user.js
└── cql/
    └── User/
        ├── findById.sql
        ├── insert.sql
        └── upsertUnique.sql
```

The directory is `cql/` (not `sql/` or `n1ql/`) but files keep the `.sql`
extension so editor syntax highlighting and the shared comment-stripper work.

---

## CQL file format

```sql
/*
 * @param  {uuid}      ?    user id
 * @return {object}
 */
SELECT id, name, email, created_at
FROM users
WHERE id = ?
```

The annotations:

- `@param {<type>} <pos> <description>` — pre-execute coercion of positional
  arguments. CQL types supported: `text`, `varchar`, `ascii`, `int`, `smallint`,
  `tinyint`, `counter`, `bigint`, `varint`, `decimal`, `double`, `float`,
  `boolean`, `uuid`, `timeuuid`, `timestamp`, `inet`, `blob`. Collection types
  (`list<text>`, `map<text,int>`, etc.) pass through.
- `@return {<shape>}` — controls the response shape:

| Annotation | SELECT | Write op | LWT (`IF` clause) |
|---|---|---|---|
| `{object}` | first row or `null` | — | — |
| `{Array}` (default for SELECT) | all rows or `null` | — | — |
| `{boolean}` | `rows.length > 0` | `true` (always) | `[applied]` value |
| `{number}` (with COUNT) | first column of first row | — | — |
| (none) for write op | — | `null` | row when applied / `null` otherwise |

---

## Lightweight transactions

CQL's lightweight transactions (`IF NOT EXISTS`, `IF version = ?`) return a
single row with an `[applied]` boolean column:

```sql
/*
 * @return {boolean}
 */
INSERT INTO users (id, email)
VALUES (?, ?)
IF NOT EXISTS
```

```javascript
var inst = new User(conn);
inst.upsertUnique(uuid, 'alice@example.com').onComplete(function(err, applied) {
    if (err) return next(err);
    if (!applied) {
        // Email already exists — handle conflict
    }
});
```

For default `@return` (no annotation), an LWT returns the existing row when
`[applied]` is `false`, so you can read the conflicting values directly.

---

## Calling entity methods

Methods return a native `Promise` with `.onComplete()` shim for backward
compatibility:

```javascript
// Promise + await
var user = await new User(conn).findById(uuid);

// EventEmitter-style callback
new User(conn).findById(uuid).onComplete(function(err, user) {
    if (err) return next(err);
    self.renderJSON(user);
});

// Direct callback (util.promisify-compatible)
new User(conn).findById(uuid, function(err, user) {
    // ...
});
```

---

## Session store via CQL `USING TTL`

CQL has no Redis-EXPIRE equivalent — TTL is set per-row at INSERT/UPDATE time.
The store wraps that idiom for express-session compatibility.

**Required schema** (the store does not auto-create):

```cql
CREATE TABLE IF NOT EXISTS sessions (
    sid  TEXT PRIMARY KEY,
    sess TEXT
) WITH default_time_to_live = 86400;
```

**Configuration**:

```json
{
  "session": {
    "connector": "scylladb",
    "contactPoints": ["127.0.0.1:9042"],
    "localDataCenter": "datacenter1",
    "keyspace": "session_store",
    "table": "sessions",
    "ttl": 86400
  }
}
```

**Bundle bootstrap**:

The framework exposes a generic `SessionStore` factory on `gina.lib`. It reads
`config/connectors.json`, looks up the entry named `session`,
and returns the connector-specific Store class — the same one-line wiring used
for every other connector (Redis, SQLite, Couchbase, MongoDB).

```javascript
var myapp        = require('gina');
var session      = require('express-session');
var SessionStore = myapp.lib.SessionStore;

myapp.onInitialize(function(event, app) {
    var ScylladbStore = new SessionStore(session);    // resolves the "session" entry → ScylladbStore class

    app.use(session({
        secret           : process.env.SESSION_SECRET,
        resave           : false,
        saveUninitialized: false,
        store            : new ScylladbStore()
    }));

    event.emit('complete', app);
});

myapp.onError(function(err, req, res, next) { next(err); });
myapp.start();
```

The factory resolves the `connectors.json` entry named `session` — the name
comes from `express-session`'s function name, which is read-only — and expects
its `connector` field to be `"scylladb"`.
No framework path or version string ever appears in user code — `require('gina')`
and the `lib.SessionStore` factory shield bundles from version drift.

**API mapping**:

| Express-session method | CQL statement |
|---|---|
| `set(sid, sess, fn)` | `INSERT INTO sessions (sid, sess) VALUES (?, ?) USING TTL <maxAge>`, after a `SELECT` when the store loaded the session |
| `touch(sid, sess, fn)` | a `SELECT`, then `UPDATE sessions USING TTL <maxAge> SET sess = ? WHERE sid = ?` |
| `get(sid, fn)` | `SELECT sess FROM sessions WHERE sid = ?` |
| `destroy(sid, fn)` | `DELETE FROM sessions WHERE sid = ?` |
| `length(fn)` | `SELECT COUNT(*) AS n FROM sessions` |
| `clear(fn)` | `TRUNCATE sessions` |
| `all(fn)` | `SELECT sid, sess FROM sessions` |

`touch()` rewrites the row as it was just read, with a fresh TTL — CQL has no way to
extend TTL without rewriting.

A CQL write creates an absent row, so the store reads the row first, and skips the write when
it is gone ([what a store writes](/guides/sessions#what-a-store-writes)). The read and the write
are two statements: a logout that falls between them is not seen.

`length()`, `clear()`, and `all()` are full-table scans — expensive on large
tables. Avoid in hot paths.

---

## Trade-offs

**Pros**:

- Massive horizontal scaling (linear with node count up to thousands of nodes)
- Predictable low-latency single-partition reads/writes
- Native TTL support — automatic session expiry without a sweeper job
- Same wire protocol on ScyllaDB and Cassandra — zero migration cost between them

**Cons**:

- No JOINs — denormalize at write time or join in the application
- Partition key + clustering key data model — not relational
- Token-aware routing only on Node.js (shard-aware requires Python / Java / Go / Rust)
- `COUNT(*)`, `TRUNCATE`, full-table SELECT are expensive cluster operations

If your workload is heavily relational, prefer
[PostgreSQL](/guides/models) or [MySQL](/guides/models). If you need a
document store, prefer [Couchbase](/data/couchbase-orm) or
[MongoDB](/data/connectors-mongodb).

---

## Reference reading

- [cassandra-driver API documentation](https://docs.datastax.com/en/developer/nodejs-driver/latest/)
- [CQL syntax reference (ScyllaDB)](https://docs.scylladb.com/stable/cql/)
- [Cassandra data modeling guide](https://cassandra.apache.org/doc/latest/cassandra/developing/data-modeling/intro.html)
- [Connectors reference](/reference/connectors)
