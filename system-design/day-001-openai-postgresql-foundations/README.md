# Day 001 — OpenAI: PostgreSQL at ChatGPT scale

> Archive note: Markdown adaptation of the available lesson history, including the expanded beginner lesson and initial digest topics. The original full chat transcript could not be exported verbatim. Illustrations and numerical exercises below are teaching examples unless marked as reported.

Original article: [Scaling PostgreSQL to power 800 million ChatGPT users](https://openai.com/index/scaling-postgresql/) — Bohan Zhang, OpenAI, January 22, 2026.

## What problem are we studying?

When a person opens ChatGPT, a system may need to retrieve account information and conversation metadata. This is a useful conceptual example, not a disclosed request trace. A relational database stores structured records and provides queries and consistency. At small scale, a single database is convenient. At large scale, the same machine has finite CPU, memory, disk throughput, connections and network bandwidth. A request arriving faster than the system can process it must wait, fail or be deliberately rejected.

## Fundamentals

- **CPU:** Executes query plans, joins, sorts and application work.
- **RAM:** Keeps frequently accessed pages and intermediate data available; disk access is generally slower.
- **Disk:** Persists data and write-ahead logging (WAL).
- **Network:** Carries queries, replies and replication traffic.
- **QPS:** Queries per second, not users or requests per second. One request can issue many queries.

Latency measures the time one operation takes; throughput measures completed work per unit of time. Capacity is the sustainable work rate for a specified workload and latency objective. A machine serving 100 queries per second cannot indefinitely absorb 150 queries per second. An extra 50 queries queue each second unless traffic is reduced.

### Worked overload example

Suppose 600 requests per second each cause two queries. The database receives 1,200 QPS. If it can sustain 1,000 QPS, the queue grows by 200 queries each second: after five seconds another 1,000 queries are waiting. Retries can increase arrival rate further. These numbers are illustrative.

### Vertical and horizontal scaling

Vertical scaling means buying a more powerful machine. Horizontal scaling means using more machines. Read replicas can add read capacity without distributing ownership of writes; sharding distributes the data itself.

~~~mermaid
flowchart LR
  C[Clients] --> A[Application]
  A -->|Writes| P[(Primary)]
  A -->|Eligible reads| R1[(Replica 1)]
  A -->|Eligible reads| R2[(Replica 2)]
  P -->|WAL replay| R1
  P -->|WAL replay| R2
~~~

A read-heavy workload can benefit from replicas, but writes remain limited by the primary. Replication lag means a replica may return an older value. For a read immediately after a write, route to the primary or use a consistency mechanism appropriate to the application.

## Read the real article

**Reading checkpoint:** Read the introduction and the discussion of scaling pressure in the original article. Identify what OpenAI actually reports, versus the conceptual architecture above.

The initial digest highlighted the reported scale: 800 million users, millions of queries per second, roughly 50 read replicas, five-nines availability and more than tenfold scale growth. These are article-era figures, not claims about today's workload; consult the source for precise context. OpenAI discusses a single-writer PostgreSQL architecture serving a large read workload, and the challenges of overload. A retry storm is especially dangerous because a slow database causes timeouts and retries, increasing load on the same database.

~~~mermaid
flowchart LR
  A[Load spike] --> B[Slow database]
  B --> C[Application timeouts]
  C --> D[Retries]
  D --> B
~~~

## High availability and recovery

A replica can also be a candidate for promotion after primary failure. High availability is not infinite capacity. Failover must identify failure, avoid conflicting writers, choose a sufficiently up-to-date standby and redirect clients. WAL records changes before data pages are permanently written and supports crash recovery and replication.

Five nines, 99.999%, corresponds to about 5.26 minutes of unavailability per 365-day year if calculated as a simple annual time budget. A real service may define availability differently.

## Preview of engineering techniques

A query that joins many tables may be expensive. Indexes narrow searches, connection pools reuse connections, caching avoids repeated work, and replicas spread eligible reads. These are complementary techniques, not replacements for one another. Consider a 12-table query or a connection setup taking 50 ms versus a reused connection taking 5 ms as illustrative teaching scenarios, not OpenAI measurements.

Caching can improve latency but introduces freshness, invalidation and stampede risks. Pooling helps control database sessions but can introduce waiting and transaction-mode limitations. Read replicas introduce lag and do not increase single-primary write capacity. Sharding can improve write scalability but adds routing, distributed transactions and operational complexity.

## Practice lab

Run PostgreSQL locally:

~~~sh
docker run --name pg-learning -e POSTGRES_PASSWORD=learn -p 5432:5432 -d postgres:17
docker exec -it pg-learning psql -U postgres
~~~

~~~sql
CREATE TABLE users (
  id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  name text NOT NULL
);
INSERT INTO users (name) VALUES ('Asha'), ('Ravi');
SELECT * FROM users WHERE id = 1;
~~~

Try adding more data, inspecting EXPLAIN, and measuring the difference between retrieving one row and scanning the table. A follow-up project can use PostgreSQL, Redis, PgBouncer and Prometheus/Grafana to compare connection count, cache hits, latency and error rate.

## Knowledge checks

1. If one request makes 8 queries, what load do 100 requests/s produce?
2. What is the difference between horizontal scaling with replicas and sharding?
3. Why could a retry make an overload incident worse?
4. Does replication guarantee all reads see the latest write?

## Answers

1. 800 QPS, assuming each request issues all eight queries.
2. Replicas copy a dataset; shards own different subsets.
3. Extra attempts compete for the same saturated resource.
4. Not with asynchronous replication, where replay may lag.

## Interview practice

- **How would you scale a read-heavy service?** Measure queries and bottlenecks, optimize queries, then consider caching and replicas while accounting for consistency and lag.
- **Why not add unlimited connections?** Connections and active queries consume resources; uncontrolled concurrency can increase queueing. Use bounded pools and admission control.
- **How do you handle database failure?** Detect it, isolate affected work, perform safe failover, control retries, recover and verify data consistency.

## Further study

[PostgreSQL documentation](https://www.postgresql.org/docs/current/) · [High availability](https://www.postgresql.org/docs/current/high-availability.html) · [WAL](https://www.postgresql.org/docs/current/wal-intro.html)

Next: indexes, joins, transactions, MVCC, connection pooling, caching and sharding.
