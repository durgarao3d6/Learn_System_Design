# Day 017 — Original study guide

> Archived from the original lesson attachment (12 pages). Prose, examples and exercises are transcribed from that attachment; formatting and page-based navigation are adapted to Markdown. Diagrams are cropped directly from the original pages, not regenerated. [Primary engineering article](https://openai.com/index/scaling-postgresql/).

<!-- Original page 1 -->

## Day 017 | OpenAI PostgreSQL under pressure

SYSTEM DESIGN TEXTBOOK • 15 DECEMBER 2026 • BEGINNER / INTERMEDIATE

Today we finish the reliability analysis begun in Day 016, using the database foundations from Day 015. The goal is to reason about a production system when several individually reasonable components interact badly. You do not need to have the earlier lessons available.

### Central reading

Scaling PostgreSQL to power 800 million ChatGPT users — Bohan Zhang, OpenAI, January 22, 2026. [1] ([link](https://openai.com/index/scaling-postgresql/))

Read the original article alongside this lesson. The article was retrieved in full for this edition. Its reported deployment status is historical, not a claim about the system today. Source facts are marked [1]; all numerical exercises and diagrams are teaching models unless explicitly stated otherwise.

### Contents and study plan (65–75 minutes)

2 Foundations: indexes, joins and transactions — 8 min

3 MVCC, pools, caches and shards — 8 min

4 Initial design and scaling decision — 6 min

5 Primary protection and query optimization — 7 min

6 Failover and workload isolation — 6 min

7 Connection pooling and caching — 7 min

8 Replica scaling and rate limits — 7 min

9 Schema management and results — 6 min

10 Exercises and knowledge checks — 8 min

11 Answers and interview practice — 8 min

12 Reading checklist and references



<!-- Original page 2 -->

## 1 | Foundations: how work reaches a database

A conversational product has model-serving infrastructure and application infrastructure. The latter may need account state, permissions and conversation metadata. These are example entities, not OpenAI schema disclosures. A backend can fail to serve a request even when the model is healthy, because a required database operation cannot finish.

![Original page 2, figure 1](diagrams/figure-01.png)

**Figure text:** Client Backend Database Persistent · data

Illustrative request flow; not a disclosed production topology.

### Indexes and joins

An index is an ordered or otherwise searchable auxiliary structure. A B-tree narrows the search through pages of keys; it can avoid reading every row. For a query filtering by user and sorting by time, an index on (user_id, created_at) may support both operations. Every extra index consumes space and can add write work. The planner may still choose a sequential scan when many rows match.

```
SELECT id FROM conversations
WHERE user_id = 42 ORDER BY created_at DESC LIMIT 20;
CREATE INDEX ON conversations(user_id, created_at DESC);
```

A join matches related rows. A nested-loop join searches the inner input for each outer row; a hash join builds a lookup structure; a merge join walks sorted inputs. Joining two independent collections of 100 and 20 rows on the same owner can produce 2,000 combinations. An ORM (object-relational mapper) may generate such SQL without making its cost obvious. Inspect EXPLAIN plans and actual execution on safe test data. [2]

### Transactions and visibility

A transaction groups operations. Atomicity means all or none; consistency means constraints are preserved; isolation defines concurrent visibility; durability concerns survival of committed changes. A read followed by a write may need to use the primary within the same transaction. Sending the read to a lagging replica can make the decision depend on obsolete state.



<!-- Original page 3 -->

## 2 | Foundations: the scaling toolkit

### MVCC and vacuum

Multiversion concurrency control (MVCC) lets a reader see a suitable row version while another transaction updates it. PostgreSQL normally creates a new tuple version on update. Old versions may remain visible to older snapshots. Vacuum makes eligible space reusable; it does not normally shrink the file. Long-lived snapshots can delay cleanup. Heap-only tuple (HOT) updates can avoid some index maintenance when conditions permit. [2]

![Original page 3, figure 2](diagrams/figure-02.png)

**Figure text:** Old tuple status=A · Update creates version · New tuple · status=B · Vacuum when safe

Illustrative request flow; not a disclosed production topology.

### Connection pooling

A connection is a database session, not a query. A pooler reuses server connections across clients. Transaction pooling releases a connection at transaction end; statement pooling releases it after a statement and cannot support ordinary multi-statement transactions. Session-dependent features require care. [3]

### Caching and sharding

A cache stores reusable results. A hit avoids a database read; a miss requires retrieval. A per-key lease can coordinate concurrent misses. Replication copies data to additional servers, whereas sharding assigns different subsets of data to different servers. Replicas help distribute reads but do not divide the primary write workload. Sharding can divide writes, at the cost of routing, rebalancing and cross-shard operations.

Worked example: 400 application processes each open 20 connections, producing 8,000 sessions. If 10,000 transactions per second each hold a server connection for 8 ms, Little’s law gives 80 occupied connections on average. That does not imply a pool size of exactly 80: bursts, queueing and database capacity still matter.



<!-- Original page 4 -->

## 3 | Initial design and scaling decision

Original reading: Cracks in our initial design [1], source lines 49–56. Use the article’s contents menu to jump to this heading. ([link](https://openai.com/index/scaling-postgresql/))

Original reading: Scaling PostgreSQL to millions of QPS [1], source lines 57–62. Use the article’s contents menu to jump to this heading. ([link](https://openai.com/index/scaling-postgresql/))

Article evidence [1]. Cache misses, costly joins and write surges caused overload. One Azure PostgreSQL primary serves writes; nearly 50 replicas serve reads. Load grew over 10×. New tables are prohibited; shardable write workloads move to Cosmos DB or similar systems.

### Why an overload becomes self-reinforcing

![Original page 4, figure 3](diagrams/figure-03.png)

**Figure text:** Cache failure More DB work Longer queues Timeouts and retries

Illustrative request flow; not a disclosed production topology.

Suppose a database can complete 10,000 queries per second and receives 12,000. Without admission control, the queue grows by 2,000 per second. After five seconds, 10,000 requests are waiting, roughly one second of service work. If clients time out and retry, they may add work while the original queries continue executing. The database is not necessarily broken; the workload has exceeded its sustainable capacity.

### Before and after: a decision, not a total rewrite

![Original page 4, figure 4](diagrams/figure-04.png)

**Figure text:** Existing apps One writer Read replicas

Illustrative request flow; not a disclosed production topology.

![Original page 4, figure 5](diagrams/figure-05.png)

**Figure text:** Existing reads PostgreSQL New write work Sharded store

Illustrative request flow; not a disclosed production topology.

The second diagram represents workload placement, not a serial request path: existing read-heavy workloads stay on PostgreSQL while suitable new write-heavy workloads use partitioned storage. Rewriting hundreds of endpoints to shard existing relational data would impose a substantial migration burden. A reasonable alternative is to move only the workloads that consume scarce write capacity. The cost is operating more than one storage system and managing migration correctness.

Checkpoint: Why is adding a read replica not a solution to a saturated writer? Explain using ownership of data and the replication stream.



<!-- Original page 5 -->

## 4 | Protect the primary and simplify queries

Original reading: Reducing load on the primary [1], source lines 63–67. Use the article’s contents menu to jump to this heading. ([link](https://openai.com/index/scaling-postgresql/))

Original reading: Query optimization [1], source lines 68–72. Use the article’s contents menu to jump to this heading. ([link](https://openai.com/index/scaling-postgresql/))

Article evidence [1]. Redundant writes were removed; lazy writes and throttled backfills reduce peaks. A 12-table join caused severe incidents; ORM review and idle-transaction timeouts help.

### Read routing is a correctness decision

Imagine a user changes a permission and immediately performs an action requiring it. A replica may still contain the old permission. A system can route that decision to the primary, wait for a replication position, or use a carefully designed session consistency mechanism. These are general alternatives, not disclosed OpenAI routing rules. A read inside a write transaction generally needs the transaction’s own connection and visibility semantics.

### Moving work without creating an N+1 problem

Consider retrieving 100 conversations and their owners. One database join may be cheap if indexed. Alternatively fetch the conversations, collect distinct owner IDs, retrieve owners in one batched query and assemble a dictionary in application memory. Fetching each owner separately would create up to 101 requests. Splitting queries can reduce database CPU but increases network overhead and can observe inconsistent snapshots unless the design accounts for that.

```
SELECT id, user_id FROM conversations LIMIT 100;
SELECT id, name FROM users WHERE id IN (...);
-- Combine by user_id in application memory.
```

### A small optimization at high frequency

If a query uses 4 ms of CPU and runs 20,000 times per second, it consumes 80 CPU-seconds per second. Reducing it to 1 ms saves 60 CPU-seconds per second in this model. CPU time is not the same as end-to-end latency. Measure both, and check whether the optimization merely moves work to another saturated resource.

Checkpoint: Why can an idle transaction harm performance even while executing no SQL?



<!-- Original page 6 -->

## 5 | Failover and workload isolation

Original reading: Single point of failure mitigation [1], source lines 73–78. Use the article’s contents menu to jump to this heading. ([link](https://openai.com/index/scaling-postgresql/))

Original reading: Workload isolation [1], source lines 79–83. Use the article’s contents menu to jump to this heading. ([link](https://openai.com/index/scaling-postgresql/))

Article evidence [1]. Critical reads use replicas; a hot standby protects the writer. Regional replica headroom and separate priority/product instances limit failure impact.

### Failover is not the same as read scaling

![Original page 6, figure 6](diagrams/figure-06.png)

**Figure text:** Writer fails Standby promotion · Reconnect Writes resume

Illustrative request flow; not a disclosed production topology.

A hot standby is a replica prepared for promotion. During a writer failure, read-only features can remain available if their dependencies do not require a write or a primary read. Write requests may fail or time out. A timeout after a commit is ambiguous: the application may not know whether the operation succeeded. Idempotency keys or a unique operation identifier can make retries safer. Exact failover times and durability settings are not disclosed in the article.

### Capacity after losing a replica

Imagine three replicas, each safely serving 5,000 QPS, with total traffic of 9,000 QPS. Normally each serves 3,000. After one fails, the remaining two each serve 4,500, still below their safe capacity. If total demand were 12,000, each survivor would receive 6,000 and overload. This is why redundancy without headroom is insufficient.

### Noisy neighbors

![Original page 6, figure 7](diagrams/figure-07.png)

**Figure text:** Interactive reads Priority pool Dedicated replica group

Illustrative request flow; not a disclosed production topology.

![Original page 6, figure 8](diagrams/figure-08.png)

**Figure text:** Background jobs Separate pool Separate replica group

Illustrative request flow; not a disclosed production topology.

A background query can monopolize CPU, disk bandwidth or connections. Isolation makes it harder for that query to disrupt interactive traffic. It also fragments capacity: idle resources in one group may not be immediately usable by another. Shared dependencies, especially the writer and replication stream, can still transmit failures. Isolation reduces blast radius rather than eliminating it.

Checkpoint: Which functions can remain available during a writer failure, and which cannot? State the consistency assumptions.



<!-- Original page 7 -->

## 6 | Connection pooling and cache storms

Original reading: Connection pooling [1], source lines 84–89. Use the article’s contents menu to jump to this heading. ([link](https://openai.com/index/scaling-postgresql/))

Original reading: Caching [1], source lines 90–95. Use the article’s contents menu to jump to this heading. ([link](https://openai.com/index/scaling-postgresql/))

Article evidence [1]. Connection storms hit Azure’s 5,000 limit. Regional PgBouncer deployments reduced benchmark connection time from 50 to 5 ms. Per-key cache leases suppress duplicate reads.

### Pooling topology and limits

![Original page 7, figure 9](diagrams/figure-09.png)

**Figure text:** Regional clients Kubernetes · Service · PgBouncer · pods · Read replica

Illustrative request flow; not a disclosed production topology.

Kubernetes is a container orchestration system; a pod is a unit running one or more containers, and a Service provides a stable network endpoint. The article describes per-replica pooler deployments with multiple pods and a shared Service. The exact pod counts and pool sizes are undisclosed. A pooler is not infinite capacity: its queue needs deadlines and bounded admission. Regional placement reduces the time connections are occupied by network delays.

### Static cache simulation

Assume 100,000 reads per second and a 99% hit rate. The database receives 1,000 reads per second. If the hit rate falls to 90%, it receives 10,000. Now suppose 600 simultaneous misses refer to one key. Without coordination they can produce 600 database reads. With successful coalescing, one lease holder fetches the value and the others wait or retry the cache lookup.

![Original page 7, figure 10](diagrams/figure-10.png)

**Figure text:** 600 misses One lease · holder · One DB read Fill cache

Illustrative request flow; not a disclosed production topology.

A lease expires so a crashed holder does not block everyone forever. A slow holder may resume after expiry, so ownership validation or version checks may be necessary. A cache-wide outage or misses on distinct keys cannot be solved by per-key coalescing alone. Use bounded fallback traffic and, where acceptable, stale data. These are design suggestions, not claims about OpenAI’s implementation.

Checkpoint: Why does a 90% hit rate not necessarily mean a healthy database?



<!-- Original page 8 -->

## 7 | Replication fan-out and admission control

Original reading: Scaling read replicas [1], source lines 96–101. Use the article’s contents menu to jump to this heading. ([link](https://openai.com/index/scaling-postgresql/))

Original reading: Rate limit [1], source lines 102–106. Use the article’s contents menu to jump to this heading. ([link](https://openai.com/index/scaling-postgresql/))

Article evidence [1]. Cascading replication was in testing, not deployed. Admission controls span application, pooler, proxy and query layers; ORM query digests can be blocked.

### WAL fan-out

Write-ahead logging (WAL) records changes for recovery and replication. A direct replica receives the stream from the primary. Suppose WAL is generated at 40 MB/s and 50 replicas each receive it directly: the simplified outgoing payload is 2,000 MB/s. With five relay replicas, primary payload becomes 200 MB/s, while relays still distribute the rest. Protocol overhead and compression are omitted.

![Original page 8, figure 11](diagrams/figure-11.png)

**Figure text:** Primary 50 direct · streams · Read replicas

Illustrative request flow; not a disclosed production topology.

![Original page 8, figure 12](diagrams/figure-12.png)

**Figure text:** Primary 5 relays Downstream · replicas

Illustrative request flow; not a disclosed production topology.

A relay failure can interrupt several downstream streams. Promotion and reparenting must preserve a valid WAL history; lag must be monitored at every hop. Cascading reduces primary fan-out but adds operational complexity. The article anticipates potentially more than 100 replicas; that is a goal, not a deployed count. [1]

### Rate versus concurrency

A rate limit bounds arrivals per unit time. A concurrency limit bounds outstanding work. At 2,000 QPS and 10 ms average service time, about 20 requests are in flight. At 200 ms, the same rate implies 400. A concurrency cap can protect resources when latency rises. A query digest is a normalized fingerprint grouping similar SQL statements, useful for targeting one expensive pattern rather than blocking all users.

Retries should have a deadline, a finite budget, exponential backoff and jitter (randomized delay). A timed-out request may still be running; cancellation and idempotency matter. These are general reliability practices. [4]

Checkpoint: What additional failure mode does a relay introduce?



<!-- Original page 9 -->

## 8 | Schema safety and reported results

Original reading: Schema Management [1], source lines 107–111. Use the article’s contents menu to jump to this heading. ([link](https://openai.com/index/scaling-postgresql/))

Original reading: Results and the road ahead [1], source lines 112–117. Use the article’s contents menu to jump to this heading. ([link](https://openai.com/index/scaling-postgresql/))

Article evidence [1]. Lightweight schema changes have a five-second timeout; concurrent index operations are permitted. Reported P99 is low double-digit milliseconds, availability 99.999%; one SEV-0 followed ImageGen’s over 10× write surge.

### A safe migration pattern

A schema change modifies table structure. Some changes rewrite existing rows, generating I/O and WAL; even a metadata-only change can require a lock. An illustrative expand-and-contract migration adds a nullable column, deploys compatible application code, backfills in small batches, verifies results, then removes obsolete fields only after old clients are gone. A concurrent index build reduces interference with ordinary writes but still consumes resources and can fail. [2]

```
ALTER TABLE conversations ADD COLUMN label text;
-- Backfill bounded batches in separate transactions.
-- Observe lock waits, WAL rate and replica lag.
```

For 60 million rows at 100 updates per second, a backfill takes 600,000 seconds, or about 6.94 days, ignoring pauses. At 1,000 per second it takes 16.7 hours, but may consume headroom needed by interactive requests. A migration controller could pause when latency or lag rises. This is a teaching design, not a disclosed controller.

### Interpret the metrics correctly

P99 means 99% of measured observations are at or below the reported threshold. Five-nines availability corresponds to about 5.26 minutes of unavailability per 365-day year if measured as time availability; request-based availability has a different denominator. The article does not specify all measurement details. Its ImageGen incident coincided with more than 100 million signups in a week. [1] Do not infer per-user query rates or exact downtime from these figures.

Future directions include remaining difficult write migrations and testing cascading replication; sharded PostgreSQL or other distributed stores remain possibilities. [1] The lesson is to remove bottlenecks in order of actual workload pressure rather than treating sharding as a mandatory milestone.



<!-- Original page 10 -->

## 9 | Exercises — attempt before reading answers

1. Index design. A query filters by user_id and sorts by created_at descending, returning 20 rows. Propose an index and explain one write-side cost.

2. MVCC. Session A begins Repeatable Read and selects a row. Session B updates it and commits. What does A see on its next SELECT? Why might cleanup be delayed?

3. Pooling. 300 application instances open 30 connections each. Compute the total. If 15,000 transactions/s hold connections for 12 ms, estimate average occupancy.

4. Cache failure. A service receives 250,000 reads/s. Hit rate drops from 98% to 80%. Calculate database reads before and after. What if all misses are on different keys?

5. Failover. Four replicas each safely serve 4,000 QPS. Traffic is 13,000 QPS. Can the system tolerate one replica loss without shedding load?

6. WAL. A writer produces 25 MB/s. Compare 40 direct replicas with four relay replicas. What does the calculation omit?

7. Query incident. An expensive ORM query saturates CPU. Design an immediate mitigation and a longer-term correction. Explain why unlimited retries are harmful.

8. Schema migration. Backfill 20 million rows at 50 rows/s. Estimate duration. Name three signals that could trigger a pause.

### Synthesis challenge

Draw a read-heavy service with a cache, regional poolers, a primary, standby and two read groups. Trace a cache miss, a permission update and a primary failure. Mark every place where stale data, overload or duplicate execution can occur. Do not assume all reads tolerate replica lag.



<!-- Original page 11 -->

## 10 | Answers and interview practice

1. (user_id, created_at DESC) supports filtering and ordering. Inserts and relevant updates maintain the index.

2. A sees the original version in its established snapshot. Vacuum cannot reclaim versions still needed by relevant snapshots.

3. 9,000 client sessions; 15,000 × 0.012 = 180 occupied server connections on average. Pool sizing needs headroom and testing.

4. 5,000 then 50,000 reads/s, a 10× increase. Per-key coalescing cannot eliminate distinct-key misses.

5. No. Three survivors provide 12,000 QPS, leaving 1,000 QPS above safe capacity.

6. 1,000 versus 100 MB/s primary payload; downstream traffic, overhead, compression and lag are omitted.

7. Limit or block the offending digest, protect priority traffic, then inspect execution plans and rewrite or index the query. Retries add work to an already saturated system.

8. 400,000 seconds = 4.63 days. Pause on elevated latency, replication lag or writer CPU/IO saturation.

### Three interview questions with explained answers

Why not shard immediately? Identify the bottleneck first. Replicas and caching can scale reads; removing redundant writes can protect the writer. Sharding introduces cross-partition consistency, routing and migration costs. Choose it when write/storage capacity or isolation needs justify those costs.

How do you prevent a cache outage from becoming a database outage? Coalesce same-key misses, bound distinct-key fallback traffic, reserve capacity for critical requests, and constrain retries. A cache is an optimization, not a guarantee of safe database load.

How do you preserve service during primary failure? Route eligible reads to healthy replicas, promote a standby safely, reconnect clients and use idempotency for ambiguous writes. Explain consistency limits and ensure surviving replicas have enough headroom.



<!-- Original page 12 -->

## 11 | Original article coverage and references

Use the article’s own contents menu to navigate the following headings in order. Check each after reading it and explaining the associated mechanism without looking at your notes.

[ ] Cracks in our initial design — p. 4

[ ] Scaling PostgreSQL to millions of QPS — p. 4

[ ] Reducing load on the primary — p. 5

[ ] Query optimization — p. 5

[ ] Single point of failure mitigation — p. 6

[ ] Workload isolation — p. 6

[ ] Connection pooling — p. 7

[ ] Caching — p. 7

[ ] Scaling read replicas — p. 8

[ ] Rate limit — p. 8

[ ] Schema Management — p. 9

[ ] Results and the road ahead — p. 9

### References and optional pre-reading

[1] Bohan Zhang, OpenAI, 22 Jan 2026. Original article. ([link](https://openai.com/index/scaling-postgresql/))

[2] PostgreSQL documentation: indexes ([link](https://www.postgresql.org/docs/current/indexes.html))

PostgreSQL: concurrency control ([link](https://www.postgresql.org/docs/current/mvcc.html))

PostgreSQL: routine vacuuming ([link](https://www.postgresql.org/docs/current/routine-vacuuming.html))

PostgreSQL: standby and replication ([link](https://www.postgresql.org/docs/current/warm-standby.html))

[3] PgBouncer feature reference ([link](https://www.pgbouncer.org/features.html))

[4] Google SRE: Handling Overload ([link](https://sre.google/sre-book/handling-overload/))

Scope note: the primary article was read in full. Supplementary links are optional references, not independently retrieved for this edition. Section links lead to the article and its contents menu; individual anchor URLs were not verified. SQL examples are illustrative and were not executed. Production facts are concise; the worked examples and analysis are original teaching material.


