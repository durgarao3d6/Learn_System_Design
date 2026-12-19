# Day 020 — OpenAI: Locks, contention and queueing

**Replacement lesson | 18 December 2026 sequence, recreated 19 December 2026 | 45–60 minutes**

Original Day 020 was unavailable; this new lesson connects Day 019's transaction correctness to Day 021's deadlocks. The shared inventory examples are fictional.

## Central reading

Bohan Zhang, [Scaling PostgreSQL to power 800 million ChatGPT users](https://openai.com/index/scaling-postgresql/), OpenAI, January 22, 2026. Focus on [initial scaling pressure](https://openai.com/index/scaling-postgresql/#cracks-in-our-initial-design), [query optimization](https://openai.com/index/scaling-postgresql/#query-optimization), [connection pooling](https://openai.com/index/scaling-postgresql/#connection-pooling), [rate limit](https://openai.com/index/scaling-postgresql/#rate-limit), and [schema management](https://openai.com/index/scaling-postgresql/#schema-management).

## Contents and reading plan

1. Why updates wait (7 min)
2. Types and scope of locks (8 min)
3. How waiting consumes capacity (10 min)
4. Timeouts, measurement and safe changes (8 min)
5. Article analysis (10 min)
6. Lab and practice (12 min)

## 1. A sale that stalls

Imagine Arjun's inventory service reserves a phone. His code begins a transaction, locks the stock row, then calls a remote payment API. The remote call is slow. While this transaction waits for the network, other sales that need the stock row wait behind it. The API servers look healthy, yet customers cannot check out.

A database lock is a coordination rule that controls conflicting access. Locks are not the same as MVCC snapshots: a normal read may see an earlier committed version while a conflicting writer must wait. A lock wait does not necessarily imply a deadlock; the holder can complete and release its lock.

~~~mermaid
flowchart TD
  R[Checkout A] --> TX[Transaction A: holds row lock]
  TX --> PAY[Slow remote API]
  B[Checkout B] --> W[Waits on same row]
  C[Checkout C] --> W
  W --> TX
~~~

## 2. Row, table and advisory locks

Consult [PostgreSQL explicit locking](https://www.postgresql.org/docs/current/explicit-locking.html). Statements take table-level locks as well as row-level locks where appropriate. An UPDATE acquires locks related to the rows modified; SELECT FOR UPDATE explicitly locks selected rows against conflicting updates. Ordinary SELECT typically uses MVCC and does not wait for a row-level writer merely to read a committed version. Certain DDL operations require strong table locks that conflict even with routine queries. Advisory locks let applications coordinate named resources only if all participants follow the protocol.

A transaction can release locks upon commit or rollback; some locks acquired after a savepoint can be released by rolling back to it. Keep transaction boundaries visible. Row locks are not global mutexes: unrelated rows can be processed concurrently. A single hot key can still become a serial bottleneck.

### Why the strongest lock is not always best

A stronger lock can simplify particular invariants but reduce concurrent work. Broad locking can block operations that would otherwise be safe. Choose the minimal sufficient scope, define an order for multi-row access, and measure actual wait time. Don't replace a database lock with an external distributed lock and assume correctness; leases, crashes and fencing require explicit reasoning.

## 3. Waiting is a capacity problem

Assume a fictional row can be updated by one worker at a time. If each holder occupies it for 100 ms, the ideal upper bound is roughly 10 updates/sec on that row. If remote calls stretch holding time to 2 seconds, the upper bound falls to roughly 0.5 updates/sec, ignoring overhead and parallel unrelated keys. At 20 arrivals/sec the excess accumulates. Adding API workers cannot increase the row's serial capacity.

~~~mermaid
flowchart LR
  A[More arriving requests] --> B[Lock queue]
  B --> C[Longer latency]
  C --> D[Timeouts]
  D --> E[Retries]
  E --> A
~~~

Every blocked operation may occupy an application worker, a pool slot or a database session. The exact resources depend on the architecture. Little's law relates average concurrency to arrival/completion rate and duration under stable conditions; it is not a formula for an unbounded overloaded queue.

### Better flow

Write a short transaction to reserve stock (including a reservation identifier). Commit, then communicate with a remote provider using an idempotent request. Record the resulting state in a later transaction. Use a durable outbox for required asynchronous messages or a carefully modelled reservation state machine with expiry and compensation. This changes the business semantics: there is a pending period, and you must handle remote failure and release inventory correctly.

~~~mermaid
flowchart LR
  A[Checkout] --> B[Short reserve transaction]
  B --> C[Commit reservation]
  C --> D[Remote payment with stable key]
  D --> E[Short finalize transaction]
  E --> F[Confirmed or released]
~~~

## 4. Diagnose first

Monitor lock-wait duration, active/idle-in-transaction sessions, blocked versus blocking sessions, connection saturation, request p95/p99, timeout errors, retry volume and hot keys. PostgreSQL supplies pg_stat_activity, pg_locks and pg_blocking_pids() to inspect waits. A high CPU incident, a locked row and exhausted connections may produce similar user symptoms but need different mitigation.

~~~sql
SELECT pid, state, wait_event_type, wait_event,
       pg_blocking_pids(pid) AS blockers,
       now() - xact_start AS transaction_age
FROM pg_stat_activity
WHERE datname = current_database()
ORDER BY xact_start NULLS LAST;
~~~

Use appropriate permissions and avoid exposing query parameters or sensitive data in monitoring. lock_timeout limits time spent waiting to acquire locks; statement_timeout bounds execution of a statement including waits; idle_in_transaction_session_timeout targets sessions idle within a transaction. These settings differ, and should fit the end-to-end deadline. A timeout often leaves the transaction failed; rollback before reuse. Monitor errors rather than simply increasing deadlines.

## 5. Source-grounded walkthrough

The OpenAI article starts with overload caused by traffic bursts and expensive work. The reported cascade of slow requests and retried work explains why a local resource bottleneck can become an application-level issue. The article does not disclose a specific row-lock incident; the hot row here is our teaching example.

The query-optimization section notes transaction-related vacuum obstruction and recommends managing idle transactions. This motivates keeping transactions short, while distinguishing lock contention from snapshot retention: both can be caused by long transactions, but neither mechanism should be confused with the other.

In connection pooling, the article reports using PgBouncer and a connection-establishment benchmark dropping from 50 ms to 5 ms. That does not prove a lock becomes faster. A bounded pool protects sessions from explosive growth but can shift waiting into the application. A slow transaction can retain a server connection longer than intended, therefore increasing concurrent pool demand.

Rate limiting protects the writer and expensive query paths. Shedding optional work, bounded backoff and isolation reduce the chance that delayed requests exhaust all remaining capacity. The exact timeouts in our inventory example are illustrative, not company configuration.

In schema management, OpenAI reports restricting disruptive changes and enforcing a five-second DDL timeout; some index operations may run concurrently. A migration can wait for a strong lock and affect unrelated traffic. For your own system choose migration steps by PostgreSQL version, actual lock mode, table size, rollback plan and capacity. Do not assume every ALTER TABLE rewrites a table, or that a concurrent operation can never block.

Reading checkpoint: Explain why pooling, lock time and retry rate are distinct measures. The report does not provide lock-wait percentiles or table hot-key distributions.

## 6. Lab: see waiting

Use the disposable Day 019 inventory row. Session A:

~~~sql
BEGIN;
SELECT * FROM inventory WHERE sku='laptop' FOR UPDATE;
-- Keep A open while observing B.
~~~

Session B:

~~~sql
BEGIN;
SET LOCAL lock_timeout = '2s';
UPDATE inventory SET stock = stock WHERE sku='laptop';
-- After failure:
ROLLBACK;
~~~

Before the timeout, run the monitoring query from a third session. Then COMMIT in A. Repeat B without A holding the row. Compare the two outcomes. This lab is a simulation, not an OpenAI trace.

## Exercises

1. Why can an ordinary reader succeed while an updater waits?
2. A hold time is 50 ms; estimate maximum serial updates/s on a hot row. What if it becomes 500 ms?
3. How can a network call inside a transaction increase pool pressure?
4. Differentiate lock_timeout and statement_timeout.
5. Why is staggered retry preferable to immediate synchronized retry?
6. Which measures would distinguish a lock bottleneck from CPU saturation?

## Answers

1. MVCC may expose a committed version without waiting for an incompatible row-level write; a conflicting writer needs coordination.
2. Approximately 20/s, then 2/s in an idealized serial model.
3. The holder delays competing work and occupies its connection longer, increasing queueing.
4. The former limits lock acquisition waits, the latter covers statement execution including waiting.
5. Jitter spreads attempts; bounded retries avoid adding unlimited demand.
6. Compare lock wait events, blocker relationships, transaction age, CPU utilization, query runtime and pool occupancy.

## Interview practice

**How do you investigate a slow checkout?** Trace the request, identify waiting resource, examine blockers and transaction age, test the suspected causal path and apply a safe mitigation.

**Why do we avoid I/O inside transactions?** It extends lock and connection ownership unpredictably; move external operations into a durable multi-step workflow when correctness allows.

**Does PgBouncer solve locks?** No. Pooling improves connection reuse and bounds database concurrency; optimize transaction scope and contention separately.

## References

- [OpenAI case study](https://openai.com/index/scaling-postgresql/)
- [PostgreSQL explicit locking and deadlocks](https://www.postgresql.org/docs/current/explicit-locking.html)
- [PostgreSQL monitoring database activity](https://www.postgresql.org/docs/current/monitoring-stats.html)
- [PostgreSQL client timeouts](https://www.postgresql.org/docs/current/runtime-config-client.html)

Next: a circular wait where neither transaction can proceed normally.

## Downloads and creative drafts

- [Day_020_OpenAI_PostgreSQL_Lock_contention.pdf](Day_020_OpenAI_PostgreSQL_Lock_contention.pdf)
- [Exercises and answers](exercises.md) · [Interview practice](interview-questions.md) · [References](references.md)
- [Tech with Krishna storyboard, hooks and scripts](instagram/README.md)
- [Instagram_Drafts_Day_020.pdf](instagram/Instagram_Drafts_Day_020.pdf)
- [Instagram_Carousel.pptx](instagram/Instagram_Carousel.pptx) · [Instagram_Carousel.zip](instagram/Instagram_Carousel.zip)

Drafts for review only; no Instagram publishing. Carousel PNGs are 1080 × 1350, matching the nine-slide editable portrait deck. Artwork is consistent original series art; diagrams are editable slide elements.
