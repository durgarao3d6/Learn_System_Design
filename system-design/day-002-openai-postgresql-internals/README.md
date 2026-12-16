# Day 002 — Original study guide

> Archived from the original lesson attachment (15 pages). Prose, examples and exercises are transcribed from that attachment; formatting and page-based navigation are adapted to Markdown. Diagrams are cropped directly from the original pages, not regenerated. [Primary engineering article](https://openai.com/index/scaling-postgresql/).

<!-- Original page 1 -->

SYSTEM DESIGN MASTERCLASS / DAY 002 / 30 NOVEMBER 2026

## PostgreSQL under pressure

From database internals to real production decisions at OpenAI

![Original page 1, figure 1](diagrams/figure-01.png)

**Figure text:** Application Database Read replicas

A guided chapter for a beginner. Study the concepts first, then use the verified engineering article to reason about the actual system. Suggested study time: 45–70 minutes, including the reading checkpoints and lab.

### Primary reading [1]

Scaling PostgreSQL to power 800 million ChatGPT users ([link](https://openai.com/index/scaling-postgresql/))

Bohan Zhang | OpenAI Engineering | January 22, 2026

Scope: this chapter covers the initial failure mechanisms and the first five optimization subsections. Caching is taught as a prerequisite; the remaining source sections will receive deeper treatment in Day 3. All diagrams and numerical exercises in this guide are illustrative unless stated otherwise.



<!-- Original page 2 -->

## Study map

01 Cover

02 Study map and recap

03 Indexes and query plans

04 Joins and query cost

05 Transactions and isolation

06 MVCC and maintenance

07 Connection pooling

08 Caching and sharding

09 Source analysis: initial design

10 Source analysis: primary and queries

11 Source analysis: availability and isolation

12 Source analysis: connection pooling

13 Hands-on lab

14 Knowledge check

15 Answers and references

### Recall from Day 1

A primary database handles writes; replicas can serve eligible reads. Replication is delayed by some amount of time. When incoming work exceeds sustainable capacity, requests wait and retries can increase the pressure. Today we investigate why seemingly ordinary SQL statements or new connections can consume so much capacity.



<!-- Original page 3 -->

## 1. Indexes and query plans

Imagine a users table containing a million rows. To find one email address without a useful index, PostgreSQL may inspect every row. An index is a separate data structure that helps locate rows without scanning the entire table. A B-tree index keeps searchable keys in an ordered tree. Searching it involves navigating a few levels, then locating the matching table row.

![Original page 3, figure 2](diagrams/figure-02.png)

**Figure text:** Email lookup B-tree index Matching row

A full scan can still be the right plan if a query needs most rows. An index is not free: inserts and updates may modify index entries, and indexes occupy memory and disk. An index on a frequently changed column can make writes more expensive.

### Read a query plan

```
EXPLAIN SELECT * FROM users
WHERE email = 'a@example.com';
```

EXPLAIN shows the database optimizer’s proposed execution strategy. EXPLAIN ANALYZE actually executes the statement and measures the plan. Be careful using it on production writes or expensive queries. Compare estimated rows with actual rows, whether the plan scans a table or index, and where time is spent.

### Worked example

If a million-row scan checks every row for each of 100 requests, it may inspect 100 million rows. An appropriate index can sharply reduce that work for selective lookups. This is an illustrative count, not a benchmark; actual cost depends on caching, row size, selectivity and the plan.

Optional reading [2]: PostgreSQL indexes and EXPLAIN.



<!-- Original page 4 -->

## 2. Joins and query cost

A join combines records from related tables. Suppose users contains a user ID and subscriptions contains an owner ID and plan. A join retrieves the matching subscription alongside each user.

```
SELECT u.email, s.plan
FROM users u JOIN subscriptions s
ON u.id = s.user_id
WHERE u.id = 42;
```

PostgreSQL can use different algorithms. A nested loop takes rows from one input and searches the other input for each row. A hash join builds a lookup structure for one input and probes it with the other. A merge join walks sorted inputs. The optimizer selects a plan based on estimated cost.

### Why intermediate results matter

Suppose a user has 10 orders and each order has 5 items. Joining those tables can produce 50 rows for one user. Add a separate set of 4 matching promotions without an appropriate restriction, and the intermediate result can reach 200 rows. This is not inevitable, but it demonstrates why cardinality (number of rows) matters. CPU, memory and disk work grow as intermediate results expand.

![Original page 4, figure 3](diagrams/figure-03.png)

**Figure text:** Users Orders Items Promotions

An ORM (object-relational mapper) turns application objects into SQL. Convenient application code may create a costly join or many separate queries. Inspect generated SQL rather than assuming the abstraction is cheap. Splitting a join into bounded queries can reduce database complexity but adds network trips and may introduce inconsistent snapshots. Measure before choosing.



<!-- Original page 5 -->

## 3. Transactions and isolation

A transaction groups operations into a logical unit. For example, a transfer debits one account and credits another. If the second step fails, the first must not remain committed on its own.

```
BEGIN;
UPDATE accounts SET balance = balance - 100
WHERE id = 1;
UPDATE accounts SET balance = balance + 100
WHERE id = 2;
COMMIT;
```

ACID stands for atomicity (all or nothing), consistency (preserving defined invariants), isolation (controlling concurrent interactions), and durability (committed changes survive failures under the configured guarantees). Business correctness still requires correct application logic, constraints and appropriate concurrency control.

### Concurrent access

If a reader sees a half-completed transfer, the balance appears wrong. A database therefore controls which version of data a transaction can see. PostgreSQL normally uses Read Committed isolation: each statement sees a snapshot of committed data at the start of that statement, plus its own changes. Repeatable Read uses a stable transaction snapshot. Serializable provides stronger guarantees, but applications may need to retry transactions.

A read inside a write transaction often needs the same primary connection to see its own changes and maintain transaction semantics. Sending it to a different replica is not a transparent optimization. This is why a read-heavy workload can still impose unavoidable read load on its writer.



<!-- Original page 6 -->

## 4. MVCC and maintenance

Multiversion concurrency control (MVCC) lets reads and writes coexist using row versions. Imagine an account row with balance 100. While transaction A reads it, transaction B updates the balance to 120. PostgreSQL creates a new tuple version instead of simply overwriting the old tuple in place. A tuple is a physical row version. Visibility rules determine which transaction can see which version.

![Original page 6, figure 4](diagrams/figure-04.png)

**Figure text:** Old row: 100 UPDATE New row: 120

A reader with an older snapshot can continue to see 100 while a later reader sees 120 after commit. This helps concurrency, but creates maintenance work. Older versions cannot be removed until no relevant snapshot needs them. Once obsolete, they become reclaimable dead tuples.

### Write amplification and bloat

A tiny logical change can require a new row version, WAL records, and sometimes new index entries. This is write amplification: physical work exceeds the logical change. Repeated updates can leave dead space in tables and indexes, increasing the amount of data that must be stored or inspected. HOT (heap-only tuple) updates can avoid new index entries under suitable conditions; not all updates incur identical costs.

### Vacuum and long transactions

VACUUM makes obsolete tuple space reusable. Autovacuum runs maintenance automatically. A long-lived transaction snapshot can prevent cleanup even if the application is doing nothing with its connection. Ordinary vacuum generally does not return all freed space to the operating system. Tune maintenance against measured workload rather than disabling it.

Optional reading [3]: PostgreSQL concurrency control and routine vacuuming.



<!-- Original page 7 -->

## 5. Connections and pooling

A database connection is a communication session, not just a query. Establishing it can require network handshakes, authentication and server resources. PostgreSQL ordinarily uses a backend process for each server connection. Large numbers of idle clients can consume resources even without doing useful work.

### Before and after

![Original page 7, figure 5](diagrams/figure-05.png)

**Figure text:** Many clients Direct sessions PostgreSQL

![Original page 7, figure 6](diagrams/figure-06.png)

**Figure text:** Many clients PgBouncer PostgreSQL

PgBouncer is a connection pooler: it maintains a bounded set of server connections and lends them to clients. In transaction pooling, a server connection is assigned for a transaction and returned to the pool after it ends. Session pooling reserves it for the client session; statement pooling is more restrictive and disallows multi-statement transactions.

Illustrative example: 100 application instances each open 30 connections, creating 3,000 potential server sessions. A pool of 200 backend connections can serve more clients by reusing sessions, provided transaction throughput is sufficient. When all connections are busy, new work waits or is rejected. Pooling cannot create database CPU capacity.

### Trade-offs

Transaction pooling can break assumptions about persistent session state, temporary tables or session-level settings. Long transactions hold connections and reduce sharing. Pool sizing, idle timeouts and queue limits matter. Putting a pooler near its clients and database reduces unnecessary network delay.

Optional reading [4]: PgBouncer feature compatibility.



<!-- Original page 8 -->

## 6. Caching and sharding

A cache stores reusable results for faster retrieval. In a cache-aside design, an application checks the cache first, queries the database on a miss, and fills the cache. A hit avoids that database query. A TTL (time to live) bounds how long an entry remains valid, but invalidation or other consistency mechanisms may still be needed.

![Original page 8, figure 7](diagrams/figure-07.png)

**Figure text:** Application Cache lookup DB on miss

Suppose 10,000 lookups arrive each second and 99% hit the cache. Only 100 reach the database. If the hit rate suddenly falls to 90%, the database receives 1,000 queries per second: ten times as many. If 500 callers miss the same key, a lock or lease can allow one caller to refill it while others wait. This is request coalescing. It does not eliminate misses across different keys.

### Sharding

Sharding partitions a dataset across independent database nodes, often by a key such as user ID. Unlike replicas, which maintain copies, shards own different portions of the dataset. If users are spread evenly over four shards, 4,000 independent writes per second could be distributed as roughly 1,000 per shard. A hot key may defeat that balance.

![Original page 8, figure 8](diagrams/figure-08.png)

**Figure text:** User ID Shard router Owning shard

Sharding introduces routing, cross-shard transactions, joins, rebalancing and operational complexity. It is useful when a single writer is the limit, but only when the workload can be partitioned effectively. A migration must also preserve correctness while old and new storage systems coexist.



<!-- Original page 9 -->

## 7. Read the real blog: initial design

SOURCE CHECKPOINT [1] | Cracks in our initial design

Open the article and read this heading before continuing. ([link](https://openai.com/index/scaling-postgresql/))

### Reported facts

OpenAI describes overload incidents triggered by cache misses, costly joins and surges in writes. Retries amplified the pressure. PostgreSQL row versioning made intensive updates particularly expensive. [1]

### Engineering interpretation

These are three different triggers with a common downstream failure: the database exhausts resources. Cache misses increase the number of queries; joins increase the work per query; writes increase modification and maintenance work. Once latency rises, the upstream application may produce yet more requests through retries.

![Original page 9, figure 9](diagrams/figure-09.png)

**Figure text:** Load spike Slow queries Timeouts Retries

Consider a server processing 1,000 operations per second sustainably. If 900 normal operations plus 400 additional cache misses arrive each second, the backlog grows by about 300 per second in a simplified model. If 200 timeouts are retried, pressure grows further. A larger server buys time, but a feedback loop can consume even that headroom.

### What to look for

Identify the distinction between the initiating failure and the mechanism that spreads it. Notice that MVCC is not simply a defect: it provides concurrency benefits at the cost of version maintenance. The article does not disclose an exact timeline, individual query plans or complete incident traces. Do not infer those details.



<!-- Original page 10 -->

## 8. Read the real blog: primary and queries

SOURCE CHECKPOINT [1] | Scaling PostgreSQL to millions of QPS; Reducing load on the primary; Query optimization

### Reported facts

OpenAI moves partitionable write-heavy work to Azure Cosmos DB, reduces redundant writes and throttles backfills. Existing PostgreSQL remains unsharded. A 12-table query contributed to severe incidents; the team reviews ORM SQL and uses idle transaction timeouts. [1]

### Why not shard everything immediately?

A legacy application may assume all related records live in one database. Sharding changes how each affected endpoint finds, joins and modifies those records. The source identifies migration complexity across hundreds of endpoints as a reason to defer full PostgreSQL sharding. The architectural decision is not simply which database has better theoretical scaling; it is also how much migration risk the organization can tolerate.

### Why reduce primary load?

Offloading eligible reads frees CPU and connections for writes. Correctness-sensitive transaction reads stay with their writer. Removing unnecessary writes shrinks not just immediate modification work but also downstream WAL and version cleanup. Lazy writes can smooth bursts when delaying persistence is acceptable; they are inappropriate where immediate durability is required.

### Why optimize query shape?

A large join may require costly intermediate results or a bad plan. Moving selected logic into the application can bound the database work, but introduces additional data transfer and consistency concerns. Avoid generalizing the reported 12-table incident into a rule that all joins are bad. The exact query and its execution plan are not published.



<!-- Original page 11 -->

## 9. Read the real blog: availability and isolation

SOURCE CHECKPOINT [1] | Single point of failure mitigation; Workload isolation

### Reported facts

Critical reads were redirected to replicas. The writer has a hot standby, regions have spare replica capacity, and traffic is separated by priority and product. [1]

![Original page 11, figure 10](diagrams/figure-10.png)

**Figure text:** Critical reads Replica tier Read results

![Original page 11, figure 11](diagrams/figure-11.png)

**Figure text:** Writes Primary HA standby

### Engineering interpretation

A read service should not unnecessarily depend on a healthy writer if it can tolerate the relevant consistency constraints. This reduces blast radius: the fraction of the system affected by a component failure. It does not mean writes remain available during a primary outage. Failover still requires safe promotion and reconnection.

Workload isolation addresses a different failure mode. Imagine an optional recommendation feature and a login feature sharing a replica. If expensive recommendations consume all CPU, login may become slow despite its efficient query. Separate capacity pools prevent that particular competition. Isolation costs extra capacity and complicates routing, but can protect important service paths. A shared dependency can still cause correlated failure.

### Checkpoint question

If one regional replica fails, can the remaining replica absorb the entire regional workload? If each of two replicas is already at 80% capacity, losing one would demand 160% of the survivor’s original capacity. Redundancy without spare capacity is insufficient. This example is hypothetical; the article does not report per-region utilization.



<!-- Original page 12 -->

## 10. Read the real blog: connection pooling

SOURCE CHECKPOINT [1] | Connection pooling

### Reported facts

The article reports a 5,000-connection ceiling, PgBouncer deployment and an average connection-time benchmark improving from 50 ms to 5 ms. Regional Kubernetes pooler deployments serve replicas. [1]

### Engineering interpretation

The 10-fold improvement concerns connection setup, not all query execution or ChatGPT response time. By reusing authenticated backend connections, the pooler removes repeated setup overhead and reduces the number of backend sessions. It also creates a place to control access when a database approaches its limits.

![Original page 12, figure 12](diagrams/figure-12.png)

**Figure text:** Local clients Pooler pods Read replica

A Kubernetes pod is a deployable unit running one or more containers; a Service provides a stable network endpoint for a group of pods. Multiple pooler pods can distribute incoming work and reduce dependence on a single process. The published description does not give pool sizes, exact routing algorithms or the full network topology.

### What can still go wrong?

When a pooler has too many upstream clients or long transactions, its queue grows. If every client retries aggressively, the pooler becomes the next chokepoint. A pool is useful when combined with limits, timeouts and healthy application behavior. Its own availability and configuration are part of the design.

### Next reading

Day 3 will analyze Caching, Scaling read replicas, Rate limit, Schema Management, and Results and the road ahead. In particular, cascading replication is a tested proposal in the article, not a disclosed production rollout.



<!-- Original page 13 -->

## 11. Hands-on lab

Use a disposable local PostgreSQL database, not a shared production environment. The following SQL can run in psql. If you already created a Day 1 database, use new table names to avoid collisions.

```
CREATE TABLE lab_users (
 id integer PRIMARY KEY, email text, plan text
);
INSERT INTO lab_users
SELECT n, 'user'||n||'@example.com', 'Free'
FROM generate_series(1,100000) AS n;
ANALYZE lab_users;
EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM lab_users
WHERE email = 'user50000@example.com';
CREATE INDEX lab_email_idx ON lab_users(email);
EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM lab_users
WHERE email = 'user50000@example.com';
```

Compare plan type, actual rows, execution time and buffers. Your results depend on hardware and cache state. Repeat both queries rather than treating a single timing as conclusive.

### Observe an update

```
UPDATE lab_users SET plan='Plus' WHERE id <= 10000;
SELECT relname, n_live_tup, n_dead_tup
FROM pg_stat_user_tables
WHERE relname='lab_users';
VACUUM (ANALYZE) lab_users;
```

Statistics are estimates and may lag; autovacuum may run independently. Do not assume the displayed dead-tuple count exactly equals the number of updated rows. Explain how the experiment relates to the article’s write-load concern.



<!-- Original page 14 -->

## 12. Knowledge check

Try these without looking at the previous pages. Use the next page to check your reasoning.

1. A selective email lookup scans a million-row table. What would you inspect and change?

2. A join suddenly produces 100 times as many intermediate records. Why might CPU rise?

3. Why cannot every SELECT inside a write transaction be routed to a replica?

4. Why can an idle transaction prevent PostgreSQL cleanup?

5. A cache hit rate changes from 99% to 90% at 10,000 lookups per second. Compute the database load before and after.

6. A connection pool is saturated even though it is much smaller than the client population. What should you measure?

7. Why might an organization migrate selected workloads rather than shard an existing database immediately?

### Interview practice

A. Design a read-heavy database system that survives failure of its writer. What operations still fail?

B. A new optional feature makes login requests slow. How do you investigate and isolate the problem?

C. How would you distinguish a connection bottleneck from a query execution bottleneck?



<!-- Original page 15 -->

## 13. Answers and references

1. Inspect the execution plan and selectivity; test a suitable index and account for write overhead.

2. Join algorithms must process intermediate rows; memory pressure can also cause disk spills. Inspect actual cardinality and filters.

3. Transaction visibility and read-your-own-writes semantics require an appropriate shared transaction context.

4. Its snapshot can still need older tuple versions, preventing safe reclamation.

5. 100 QPS before, 1,000 after: a tenfold increase.

6. Measure pool wait time, active backend sessions, transaction duration, connection errors and database resource saturation.

7. Cross-shard coordination and migration of dependent application endpoints may be expensive and risky. Move clearly partitionable workloads first.

### Interview answers

A. Route eligible reads to replicas, maintain a standby, reserve spare capacity and implement safe failover. Writes and consistency-sensitive operations may be temporarily unavailable.

B. Inspect per-feature query patterns, plans and resource usage; contain traffic and separate priority pools where feasible. Verify shared dependencies remain protected.

C. Compare time acquiring connections with time executing queries. Pool queue growth with low database utilization suggests a different issue from slow plans and saturated CPU. Both may coexist.

### Reading references

[1] Zhang, B. OpenAI Engineering (22 Jan 2026). Original article. Verified for this lesson. ([link](https://openai.com/index/scaling-postgresql/))

[2] PostgreSQL documentation: indexes and query plans. ([link](https://www.postgresql.org/docs/current/indexes.html))

[3] PostgreSQL documentation: MVCC. ([link](https://www.postgresql.org/docs/current/mvcc.html))

[4] PgBouncer feature compatibility. ([link](https://www.pgbouncer.org/features.html))

Supplementary documentation links are optional reading pointers; the primary article is the verified case-study source. Technical explanations and exercises are independent teaching material.


