# Day 019 — OpenAI: Transaction isolation and concurrent updates

**Replacement lesson | 17 December 2026 sequence, recreated 19 December 2026 | 45–60 minutes**

The original Day 019 text was unavailable. This new lesson continues Day 018's PostgreSQL study; it does not reproduce the earlier response. Examples are fictional, and article observations are identified separately.

## Central reading

Bohan Zhang, [Scaling PostgreSQL to power 800 million ChatGPT users](https://openai.com/index/scaling-postgresql/), OpenAI, 22 January 2026. Read the article alongside this guide, especially the sections on [primary load](https://openai.com/index/scaling-postgresql/#reducing-load-on-the-primary), [query optimization](https://openai.com/index/scaling-postgresql/#query-optimization), and [rate limiting](https://openai.com/index/scaling-postgresql/#rate-limit). The article gives production scaling context, not a public specification of OpenAI's business transaction schemas or isolation choices.

## Contents and reading plan

1. The inventory problem (5 min)
2. Transactions and invariants (8 min)
3. MVCC and isolation levels (10 min)
4. Lost updates and safe updates (10 min)
5. Source walkthrough and production implications (10 min)
6. Lab, exercises and answers (12 min)

## 1. The last available item

Imagine a store with one laptop in stock. Two customers press Buy simultaneously. Both API servers query the database, see stock = 1 and approve the order. If each writes stock = 0 independently, the database still shows zero stock but two orders may have been accepted. A successful SQL statement alone does not prove a business invariant is satisfied.

The valuable invariant is that confirmed orders must not exceed sellable stock. A request passes from the browser to an API to a database; the API may also send messages or call a payments service. Decide which changes must succeed together and how a response relates to that commit.

~~~mermaid
flowchart TD
  U1[Customer A] --> A1[API worker A]
  U2[Customer B] --> A2[API worker B]
  A1 --> DB[(One inventory row)]
  A2 --> DB
~~~

The drawing is an illustrative architecture, not the disclosed architecture of ChatGPT.

## 2. The unit of work

A transaction groups statements into one logical operation. BEGIN starts a transaction, COMMIT makes its changes permanent under the database's durability configuration, and ROLLBACK discards uncommitted changes.

ACID: atomicity (all-or-nothing), consistency (preserve database constraints and correctly designed invariants), isolation (control what concurrent operations observe), and durability (a committed change survives specified failures). Isolation does not automatically make a flawed business rule correct.

Example: a bank transfer must debit one account and credit another in a single database transaction. If a process dies after the first statement but before commit, the transaction rolls back rather than creating a permanent partial transfer. External calls are a different problem: rollback cannot reverse an email or a remote payment. Use a durable outbox or an idempotent remote workflow when appropriate.

## 3. Snapshots, MVCC and isolation

PostgreSQL's multi-version concurrency control (MVCC) gives queries views of row versions appropriate to their snapshots. Updates generally create a new tuple version; snapshots can still need older versions. Vacuum eventually removes obsolete versions when safe. This makes concurrent reads practical, but updates still require coordination. Long transactions can retain old snapshots and worsen cleanup.

~~~mermaid
flowchart LR
  R1[Earlier snapshot] --> V1[Row version: stock 1]
  W[Committed update] --> V2[Row version: stock 0]
  R2[Later snapshot] --> V2
  V1 -->|Eventually reclaim| VAC[Vacuum]
~~~

Read PostgreSQL's [transaction isolation documentation](https://www.postgresql.org/docs/current/transaction-iso.html). At Read Committed, ordinary selects take a fresh snapshot for each statement; successive reads may differ. Repeatable Read provides a stable transaction snapshot in PostgreSQL and can reject conflicting updates. Serializable checks for nonserializable executions and may abort transactions that must be retried. PostgreSQL maps Read Uncommitted to Read Committed. A stronger level is not a substitute for carefully defining what needs protecting.

A dirty read observes an uncommitted change. A nonrepeatable read observes a changed row across two reads. A phantom changes the matching set of rows. A serialization anomaly produces a committed outcome inconsistent with any sequential ordering. PostgreSQL Repeatable Read prevents dirty, nonrepeatable and phantom reads but may allow serialization anomalies. Serializable prevents them for committed serializable transactions.

## 4. Preventing lost updates

Consider a stock row initially 1. Transaction A reads 1; B reads 1. Both compute 0; both write 0. If other application actions approve both orders, inventory is oversold. Instead, encode the precondition in an atomic statement:

~~~sql
UPDATE inventory
SET stock = stock - 1
WHERE sku = 'laptop' AND stock > 0
RETURNING stock;
~~~

The first successful update locks the row. At Read Committed, a competing updater checks the predicate against the new version when the first commits. If stock has reached zero, the second statement updates no row. Treat that as an out-of-stock outcome; do not create a confirmed order.

When a decision needs multiple related reads or writes, use an appropriate explicit lock or serializable transaction. An atomic update only protects its own invariant; for a total limit across many rows, a simple per-row check may be insufficient. Use unique and check constraints wherever they express the rule.

### Worked schedule

| Step | A | B |
|---|---|---|
| 1 | BEGIN | BEGIN |
| 2 | conditional update succeeds | tries same update; waits |
| 3 | create corresponding order and COMMIT | resumes and rechecks predicate |
| 4 | returns success | no row updated, rolls back/returns sold out |

A customer's timeout after commit does not mean the sale failed. An idempotency key and unique request record allow retries to retrieve the committed result rather than repeat the purchase.

## 5. Read the actual OpenAI article

Read the introduction and initial-design section first. The source describes a primary database with extensive replica capacity and severe overload episodes. Separate read-only work from operations that must share a write transaction. The architectural implication is that a correctness-critical read cannot blindly move to an asynchronously updated replica.

In the primary-load discussion, OpenAI explains why certain transactional reads remain on the writer. The team reduces unnecessary writes and uses other stores for suitable high-write workloads. We can infer that simplifying transactions can reduce primary demand, but the article does not specify OpenAI's transaction isolation level or invite us to assume replica reads are suitable for balances, stock or permissions.

In the query-optimization discussion, the author describes costly SQL and transaction-related cleanup concerns. A slow or abandoned transaction can hold a snapshot or locks; shorter transactions and appropriate deadlines help limit the effects. Do not claim that an inventory lost-update incident occurred at OpenAI.

In the rate-limit discussion, source evidence supports controlling expensive work and retries across layers. Serializable transactions or deadlock victims may require retries, so correctness and overload protection must work together. Retry the complete unit with bounded attempts, jitter and a shared deadline, not an endless loop.

The article reports a single Azure PostgreSQL writer, approximately 50 readers and very large read-heavy query volume. It describes cascading replication as in testing, not as deployed. These figures establish why unnecessary primary work matters, not how frequently transaction anomalies occur. The source doesn't report those metrics.

## 6. Local lab

Use a disposable PostgreSQL database. Open two psql sessions. Never use production data.

~~~sql
CREATE TABLE inventory (
  sku text PRIMARY KEY,
  stock integer NOT NULL CHECK(stock >= 0)
);
INSERT INTO inventory VALUES ('laptop', 1);
~~~

Session A: BEGIN; run SELECT for stock, then run the conditional UPDATE above without committing. Session B: BEGIN; run the same conditional UPDATE; observe waiting. In A: COMMIT. B returns no rows; ROLLBACK. Query final stock; expect 0. Reset to 1 only after both transactions finish. Try a naive read-compute-write simulation and compare the business outcome, not merely the final stock.

## Exercises

1. Why is a final stock of zero compatible with two incorrectly approved orders?
2. Distinguish a database snapshot from a lock.
3. Why might an asynchronous replica be inappropriate for a transactional stock decision?
4. If 60 operations/s each hold a transaction open for 100 ms, estimate typical concurrent operations under stable conditions.
5. Which transaction failure should be retried as an entire unit?
6. Explain why a timeout after COMMIT requires idempotency.

## Answers

1. Both operations may write the same computed value; the state hides the double approval.
2. A snapshot defines visible versions; a lock coordinates conflicting use.
3. Replica replay may lag, and a read on another connection does not share the writer transaction.
4. Little's law: 60 × 0.1 = about six concurrent operations, assuming stable averages.
5. Serialization failures require restarting the transaction, including reads and decisions; do not continue an aborted transaction.
6. The client may not know whether commit succeeded. A stable request key prevents duplicate business effects.

## Interview practice

**How do you prevent overselling?** Choose the invariant, perform a conditional update and order creation atomically, verify affected rows, and use idempotency for retry. Consider multi-row constraints separately.

**Why use Serializable cautiously?** It protects more concurrency invariants but introduces coordination overhead and possible aborts. Measure retries and latency; keep transaction scope small.

**Can a read replica serve every query?** No. Lag and transaction boundaries matter; route reads according to required consistency and verify failure behavior.

## References

- [OpenAI case study](https://openai.com/index/scaling-postgresql/)
- [PostgreSQL transactions](https://www.postgresql.org/docs/current/tutorial-transactions.html)
- [PostgreSQL transaction isolation](https://www.postgresql.org/docs/current/transaction-iso.html)
- [PostgreSQL explicit locking](https://www.postgresql.org/docs/current/explicit-locking.html)

Next: Why concurrent writes wait, and how long transactions create contention.

## Downloads and creative drafts

- [Day_019_OpenAI_PostgreSQL_Transaction_isolation.pdf](Day_019_OpenAI_PostgreSQL_Transaction_isolation.pdf)
- [Exercises and answers](exercises.md) · [Interview practice](interview-questions.md) · [References](references.md)
- [Tech with Krishna storyboard, hooks and scripts](instagram/README.md)
- [Instagram_Drafts_Day_019.pdf](instagram/Instagram_Drafts_Day_019.pdf)
- [Instagram_Carousel.pptx](instagram/Instagram_Carousel.pptx) · [Instagram_Carousel.zip](instagram/Instagram_Carousel.zip)

Drafts for review only; no Instagram publishing. Carousel PNGs are 1080 × 1350, matching the nine-slide editable portrait deck. Artwork is consistent original series art; diagrams are editable slide elements.
