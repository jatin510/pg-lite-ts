# 7-Day Plan — Build a Tiny PostgreSQL-Inspired Database

## Goal

Build a tiny relational database that supports:

```sql
CREATE TABLE users (id INT, name TEXT);

INSERT INTO users VALUES (1, 'jagdish');

SELECT * FROM users;

SELECT * FROM users WHERE id = 1;
```

Features:
- SQL parsing
- In-memory execution
- Disk persistence
- Page-based storage
- B-Tree index
- Basic WAL
- Simplified MVCC metadata

Non-goals:
- Transactions
- Concurrency
- Joins
- Query optimizer
- Replication
- Networking
- Full PostgreSQL compatibility

---

# Tech Stack

## Recommended

- TypeScript
- Bun (preferred) or Node.js
- Binary file APIs using `Buffer`
- Vitest or Jest for testing

---

# Project Structure

```txt
tinydb/
├── src/
│   ├── parser/
│   ├── repl/
│   ├── catalog/
│   ├── planner/
│   ├── executor/
│   ├── storage/
│   │   ├── heap/
│   │   ├── pages/
│   │   ├── wal/
│   │   └── btree/
│   ├── common/
│   └── main.ts
│
├── data/
│   ├── tables/
│   ├── wal/
│   └── indexes/
│
├── tests/
│
├── package.json
└── README.md
```

---

# Architecture

```txt
                +----------------+
                |      REPL      |
                +--------+-------+
                         |
                         v
                +----------------+
                |     Parser     |
                +--------+-------+
                         |
                         v
                +----------------+
                |      AST       |
                +--------+-------+
                         |
                         v
                +----------------+
                |    Planner     |
                +--------+-------+
                         |
                         v
                +----------------+
                |    Executor    |
                +--------+-------+
                         |
                         v
                +----------------+
                | Storage Engine |
                +----------------+
                  |      |      |
                  v      v      v
               Heap    WAL   BTree
```

---

# Day 1 — SQL Parser + REPL

## Goal

Run:

```sql
CREATE TABLE users (id INT, name TEXT);
INSERT INTO users VALUES (1, 'jagdish');
SELECT * FROM users;
```

## Deliverables

### REPL

```txt
db >
```

### SQL Support

- CREATE TABLE
- INSERT
- SELECT *
- WHERE equality

## Tasks

### 1. Build Tokenizer

Example:

```sql
SELECT * FROM users WHERE id = 1
```

Becomes:

```ts
[
  "SELECT",
  "*",
  "FROM",
  "users",
  "WHERE",
  "id",
  "=",
  "1"
]
```

### 2. Build AST

```ts
type Statement =
  | CreateTableStatement
  | InsertStatement
  | SelectStatement;
```

### 3. In-Memory Database

```ts
type Row = Record<string, any>;

type Table = {
  name: string;
  columns: Column[];
  rows: Row[];
};
```

### 4. Build Executor

Map:
- CREATE TABLE → create table
- INSERT → push row
- SELECT → filter rows

---

# Day 2 — Disk Persistence

## Goal

Persist tables to disk.

## Deliverables

Files like:

```txt
data/tables/users.table
```

## Tasks

### 1. Table Serialization

Simplest possible:

```txt
[length][json bytes]
```

Example row:

```json
{"id":1,"name":"jagdish"}
```

### 2. Table Metadata

Store schema:

```json
{
  "name": "users",
  "columns": [
    { "name": "id", "type": "INT" },
    { "name": "name", "type": "TEXT" }
  ]
}
```

### 3. Startup Recovery

On boot:
- load schemas
- load rows
- rebuild memory

## Learn

- serialization
- heap storage
- persistence
- storage layout

---

# Day 3 — Page System

## Goal

Move from row files to page-based storage.

# Concepts

Databases do NOT store:
- one row per file
- JSON documents

They store:
- fixed-size pages

## Page Design

### Page Size

```txt
4096 bytes (4KB)
```

## Page Layout

```txt
+-------------------+
| Header            |
+-------------------+
| Slot Directory    |
+-------------------+
| Free Space        |
+-------------------+
| Row Data          |
+-------------------+
```

## Tasks

### 1. Create Page Class

```ts
class Page {
  buffer: Buffer;
}
```

### 2. Add Slot Directory

Store offsets:

```txt
slot 0 -> offset 3800
slot 1 -> offset 3740
```

### 3. Store Rows in Pages

Return:

```ts
{
  pageId,
  slotId
}
```

This becomes your row pointer.

## Learn

- slotted pages
- tuple storage
- disk-oriented databases
- fragmentation

---

# Day 4 — B-Tree Index

## Goal

Accelerate lookups.

## Before

```sql
SELECT * FROM users WHERE id = 1;
```

Scans ALL rows.

## After

Use index:

```txt
1 -> (pageId=4, slotId=2)
```

## Tasks

### 1. Build Node Structure

```ts
type BTreeNode = {
  keys: number[];
  children: number[];
  leaf: boolean;
};
```

### 2. Implement

- search
- insert
- split

Ignore:
- delete
- balancing edge cases

### 3. Create Index File

```txt
data/indexes/users_id.idx
```

### 4. Hook Into Planner

If:
- WHERE uses indexed column

Then:
- use B-tree lookup

Else:
- full scan

## Learn

- index structures
- page locality
- logarithmic lookup
- database indexing

---

# Day 5 — WAL (Write Ahead Log)

## Goal

Durability.

# Core Idea

Before modifying pages:

WRITE TO LOG FIRST.

## WAL File

```txt
data/wal/wal.log
```

## Example Log

```txt
INSERT users {"id":1,"name":"jagdish"}
```

## Tasks

### 1. Append WAL Before Writes

Order:

```txt
WAL append
↓
flush WAL
↓
modify table
```

### 2. Recovery

On startup:
- replay WAL

### 3. Crash Simulation

Kill process midway.

Verify:
- data restored

## Learn

- durability
- crash recovery
- append-only logging
- database safety

---

# Day 6 — Simplified MVCC

## Goal

Understand PostgreSQL visibility model.

# Add Metadata

Each row:

```ts
{
  xmin: 1,
  xmax: null,
  data: {
    id: 1,
    name: "jagdish"
  }
}
```

# Meaning

## xmin

Transaction that created row.

## xmax

Transaction that deleted row.

# Visibility Rule

Visible if:

```txt
xmin committed
AND
xmax is null
```

# Tasks

## 1. Add Transaction IDs

```ts
txid++
```

## 2. Soft Delete

Instead of removing:

```ts
row.xmax = currentTx
```

## 3. SELECT Visibility Check

Filter invisible rows.

## Learn

- MVCC basics
- snapshot visibility
- why PostgreSQL avoids locks

---

# Day 7 — Cleanup + Explain + Benchmark

## Goal

Make project portfolio-ready.

# Tasks

## 1. Add EXPLAIN

```sql
EXPLAIN SELECT * FROM users WHERE id = 1;
```

Output:

```txt
Index Scan using users_id_idx
```

## 2. Benchmark

Compare:
- full scan
- index scan

## 3. Add README

Document:
- architecture
- storage
- WAL
- pages
- indexing

## 4. Add Tests

Test:
- parser
- storage
- WAL replay
- B-tree insert/search

---

# Minimal MVP Checklist

## SQL

- [ ] CREATE TABLE
- [ ] INSERT
- [ ] SELECT *
- [ ] WHERE equality

## Storage

- [ ] Disk persistence
- [ ] Page system
- [ ] Slot directory

## Index

- [ ] B-tree insert
- [ ] B-tree search

## Reliability

- [ ] WAL append
- [ ] WAL replay

## MVCC

- [ ] xmin
- [ ] xmax
- [ ] visibility rules

---

# Suggested Internal APIs

## Parser

```ts
parse(sql: string): Statement
```

## Executor

```ts
execute(statement: Statement): Result
```

## Heap Storage

```ts
insertRow(table, row): RowPointer
readRow(pointer): Row
```

## B-Tree

```ts
insert(key, pointer)
search(key)
```

## WAL

```ts
append(record)
replay()
```

---

# What To Skip

## DO NOT IMPLEMENT

- joins
- transactions
- locks
- optimizer
- networking
- vacuum
- replication
- checkpoints
- buffer pool
- parallelism

---

# Best Learning Resources

- https://cstack.github.io/db_tutorial/
- https://build-your-own.org/database/
- https://www.postgresql.org/docs/current/storage-page-layout.html

---

# Final Goal

By end of week you should understand:

- how rows are stored
- how pages work
- how indexes work
- why WAL exists
- why MVCC is powerful
- how query execution works

This is enough foundation to later:
- build analytical engines
- understand PostgreSQL internals
- contribute to query engines
- understand DataFusion execution deeply
