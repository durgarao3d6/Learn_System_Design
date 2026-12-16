# Day 018 — OpenAI and PostgreSQL

16 December 2026 · Reconstructed from the replacement study guide. The original chat response is not reproduced verbatim.

[Study PDF](lesson.pdf) · [Source](references.md) · [Tech with Krishna](instagram/)

## PostgreSQL from query to recovery

### The case study

In January 2026, OpenAI described how a primary PostgreSQL server and nearly 50 read replicas supported a read-heavy workload. Replicas can share reads, but the primary still has to ship changes to them. Click the footer to open the original engineering article.

### Follow a single request

Imagine a student opening lesson 18. The application checks permissions, then looks for a cached copy of the shared lesson. If the copy is missing, it borrows a database connection, sends a query, releases the connection and caches the result. Personal progress is loaded separately.

### A question to carry through the lesson

If 100 students open the same lesson, which work can they share? They can share the public lesson text. They should never receive one another’s grades. Choose a cache key that captures every difference in the response. The classroom examples and numbers here are illustrative.

## How the query finds a row

### Indexes narrow the search

Suppose lessons has one million rows. A sequential scan checks rows across the table. A B-tree index on id lets PostgreSQL navigate sorted keys to find candidate rows. The database may still need to visit the table to check visibility and fetch columns.

### A query to trace

SELECT l.title, a.name FROM lessons l JOIN authors a ON a.id = l.author_id WHERE l.id = 18. The filter selects the lesson. The join connects its author_id to the author record. If both ids are indexed, two targeted lookups may be enough.

### When a scan wins

A report that needs almost every lesson may run faster by reading the table in order. Maintaining extra indexes also costs storage and write time. Use EXPLAIN to inspect the planned scan and join. Compare the expected number of rows with what you know about the data.

## Two students edit the same row

### Transactions

Imagine a class with one seat left. Two students both see availability. A separate check followed by an unconditional update can oversell it. Group related writes into a transaction so the seat change and enrollment either both commit or both roll back.

### Conditional update

UPDATE classes SET seats = seats - 1 WHERE id = 18 AND seats > 0 RETURNING seats. Under Read Committed, a conflicting updater waits and rechecks the condition after the first commits. If no row returns, do not create the enrollment.

### Multiple versions

PostgreSQL uses multiversion concurrency control (MVCC). A reader can see an earlier committed version while another transaction edits the row. Writers can still block one another. Long-lived snapshots can delay removal of old versions, increasing the work of future scans.

## Why requests start waiting

### A pool is a shared budget

A pool lends existing database connections to incoming requests. With 20 connections and 50 milliseconds per query, an idealized upper bound is 20 / 0.05 = 400 queries per second. Real capacity depends on contention, overhead and how long each borrower holds a connection.

### A slower query changes the budget

If the hold time grows to 200 milliseconds, the same pool can complete about 100 queries per second. At 150 arrivals per second, the queue grows by about 50 each second until a limit intervenes. More connections may worsen contention.

### What to measure

Compare pool wait time with database execution time. High wait time and short queries suggest checking how long applications hold connections. When both rise, inspect expensive queries and resource saturation. OpenAI describes using PgBouncer to pool connections.

## When a popular key expires

### A burst of identical reads

At 9 AM, 100 students request one expired lesson before any query completes. Without coordination, all 100 could start a database read. At 50 ms per read that consumes five connection-seconds, even if many reads overlap.

### Share work per key

The first caller becomes the leader. It checks the cache again, fetches the missing lesson and stores the result. Other callers for the same key wait for that work. A successful shared fetch consumes just 0.05 connection-seconds in this example.

### Where the guarantee ends

A process-local lock coordinates only that process. Four independent servers may still perform four fetches. Put a deadline on waiting, clear failed work and stagger retries. Serve an older copy only when the application can tolerate stale data.

## Replicas, shards and recovery

### Replication copies data

The primary records changes in a write-ahead log (WAL). Replicas replay those records. A student reading from a lagging replica may temporarily see old progress. Route a freshness-sensitive read to the primary or wait for a suitable replay position.

### Sharding divides ownership

Sharding by school lets separate databases own different schools. It can distribute writes, but a report across all schools must combine results. A single very large school can still overload one shard.

### Read the article carefully

OpenAI describes direct WAL streaming to nearly 50 replicas. The article presents cascading replication as ongoing work. Relaying records through intermediate replicas could reduce primary bandwidth demand but adds dependencies during failover.

### Recovery check

After a failure, confirm which server accepts writes, prevent the old primary from accepting conflicting writes, and verify replication health. Reconcile uncertain commits before retrying a non-repeatable operation.

[Try the exercises](exercises.md) · [Interview practice](interview-questions.md)
