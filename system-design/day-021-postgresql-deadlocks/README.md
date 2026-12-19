# Day 021 — PostgreSQL: Deadlocks and transaction coordination

**Replacement lesson | 19 December 2026 | 45–60 minutes**

The available Day 021 response identified deadlocks and transaction coordination but was truncated. This is a freshly authored, source-checked replacement on the same topic, not a verbatim reconstruction.

## Central reading

Bohan Zhang, [Scaling PostgreSQL to power 800 million ChatGPT users](https://openai.com/index/scaling-postgresql/), OpenAI, January 22, 2026. This is a follow-up to the production reliability case study. The article discusses resource exhaustion, timeout and retry risks, not a documented payment deadlock. The primary technical reading for deadlocks is PostgreSQL's [explicit locking documentation, deadlocks section](https://www.postgresql.org/docs/current/explicit-locking.html#LOCKING-DEADLOCKS).

## Contents and reading plan

1. Shared resources and ordinary waits (6 min)
2. Deadlock and wait-for graphs (9 min)
3. Detection and recovery (8 min)
4. Prevention and controlled retry (10 min)
5. Distributed coordination and article application (10 min)
6. Lab and exercises (12 min)

## 1. Two transfers

Arjun's fictional payments service handles a transfer of 500 from account A to account B at the same time as a transfer of 200 from B to A. Each operation must update both balances as one database transaction. Assuming initial balances of 1,000 each, correct results after both complete are A = 700 and B = 1,300. The total stays 2,000. This is an illustrative database exercise, not financial advice or a description of a live payment service.

A transaction that debits A holds a conflicting row lock. If another transaction also wants A, it waits until the first transaction releases the lock. This can be ordinary waiting: someone can finish. But if the first transaction also needs a row locked by the second, neither can finish normally.

## 2. The deadlock schedule

| Step | Transaction T1 (A to B) | Transaction T2 (B to A) |
|---|---|---|
| 1 | Locks A | |
| 2 | Holds A | Locks B |
| 3 | Requests B and waits | Holds B |
| 4 | Holds A | Requests A and waits |

~~~mermaid
flowchart LR
  T1[Transaction T1] -->|holds| A[Account A]
  T2[Transaction T2] -->|holds| B[Account B]
  T1 -.->|waits for| B
  T2 -.->|waits for| A
~~~

In a wait-for graph, transactions are nodes. An arrow points from a waiting transaction to the transaction blocking it. In this simple model, T1 waits for T2 and T2 waits for T1.

~~~mermaid
flowchart LR
  T1[Transaction T1] -->|waits for B| T2[Transaction T2]
  T2 -->|waits for A| T1
~~~

A cycle is the central signal in a basic exclusive-resource wait-for graph. PostgreSQL's actual algorithm also reasons about lock wait queues; don't assume this two-node drawing describes all internal details. Contrast ordinary waiting (T1 waits for T2, which can finish) with a closed cycle. Time spent waiting alone does not establish deadlock.

## 3. Recovery

PostgreSQL detects deadlock and aborts one participating transaction to release its locks. The application can receive SQLSTATE 40P01. The selected victim is not guaranteed. The surviving transaction may proceed; the victim's uncommitted changes roll back. The application may rerun the entire transaction, including reads and validation, if the operation is safe to retry.

Consider T2 aborting after locking B. Its debit is rolled back; T1 obtains B and commits. A = 500, B = 1,500 after T1 alone. If T2 then safely retries and commits, the final balances become 700 and 1,300. This arithmetic assumes sufficient funds, both transfers accepted, and no other activity. The database doesn't automatically reattempt arbitrary application work.

~~~mermaid
flowchart TD
  A[Begin transaction] --> B[Conflicting locks]
  B --> C{Deadlock detected?}
  C -->|Victim| D[Abort and rollback]
  D --> E[Locks released]
  E --> F{Safe retry?}
  F -->|yes, bounded| A
  F -->|no| G[Return controlled failure]
  C -->|Survivor| H[Continue then commit]
~~~

A deadlock abort differs from a serialization failure (SQLSTATE 40001), lock timeout or network failure. A network failure during commit can make the outcome unknown; use idempotency and reconcile results instead of blindly retrying. A database rollback cannot undo an external service side effect.

## 4. Prevention: resource order

For all transfers, lock accounts in ascending ID order before changing balances. Both T1 and T2 attempt to lock A, then B. One waits for A while the other holds both and can finish. This prevents cycles caused by inconsistent acquisition order for these resources when every path follows that same order. Other tables, triggers or inconsistent code can still produce deadlocks.

~~~mermaid
flowchart TD
  T1[Transfer A to B] --> LA[Lock account A first]
  T2[Transfer B to A] --> LA
  LA --> LB[Lock account B second]
  LB --> U[Validate and apply debit/credit]
  U --> C[Commit]
~~~

Acquire necessary locks consistently, reduce transaction duration, avoid network work inside transactions and design safe retry. A common ordering is a design convention, not a global guarantee across every dependency.

### Worked retry budget

Illustrative pseudocode:
~~~python
for attempt in range(3):
    try:
        return run_whole_transfer_transaction(request_id)
    except RetryableTransactionError as error:
        if error.sqlstate not in ("40P01", "40001") or attempt == 2:
            raise
        # Ensure the failed transaction has rolled back.
        sleep_with_jitter(base_ms=50 * (2 ** attempt))
~~~

Production code also needs a request deadline, connection cleanup, idempotency and domain checks. With 50 ms then 100 ms base waits, the two retry delays total 150 ms before jitter and execution. Do not treat these numbers as OpenAI settings. Measure retry ratio and total latency. If a surge is underway, cap attempts and shed work so recovery does not increase demand indefinitely.

## 5. Cross-service coordination and article application

A single database transaction can atomically update both account rows. If records live on separate databases, ordinary local transactions cannot make them jointly atomic. Two-phase commit uses a coordinator and prepared participants; it introduces durable coordination state and can leave prepared work waiting after failures. A saga coordinates local transactions and compensating actions; it does not generally offer identical isolation or instant rollback. Payment and ledger domains require careful invariant design, reconciliation, durable records, authorization and audit. Avoid treating loosely coupled operations as a financial transaction merely by retrying both.

Read the OpenAI article in its original order. The initial-design section describes database overload amplified by retry behavior. The primary-load section explains why work that must participate in a write transaction remains on the writer. Query optimization and timeout controls motivate short transactions and cleanup. Connection pooling cannot resolve a logical circular wait, but slow or blocked work can prolong pool occupancy. Rate limiting limits retry amplification. Schema changes can introduce additional lock interactions, so migration procedures should be tested with concurrent workload.

The article reports reliable operation for an enormously read-heavy workload, while remaining cautious about additional write pressure and scaling. It does not disclose deadlock rates, transfer logic, wait-for graph implementation details, or specific retry counts. The deadlock scenario is a general PostgreSQL lesson grounded in PostgreSQL documentation, not an OpenAI incident. For production learning, inspect actual errors and distinguish failures before choosing mitigation.

## 6. Lab: create and resolve a deadlock

Use a disposable local PostgreSQL database and two psql sessions.

~~~sql
CREATE TABLE accounts (
 id integer PRIMARY KEY,
 balance integer NOT NULL CHECK (balance >= 0)
);
INSERT INTO accounts VALUES (1,1000),(2,1000);
~~~

Run in A: BEGIN; UPDATE accounts SET balance=balance-500 WHERE id=1; then pause.
Run in B: BEGIN; UPDATE accounts SET balance=balance-200 WHERE id=2; then pause.
Run in A: UPDATE accounts SET balance=balance+500 WHERE id=2; it waits.
Run in B: UPDATE accounts SET balance=balance+200 WHERE id=1; a deadlock can occur. Observe which session gets the error. ROLLBACK the victim; COMMIT the surviving full transfer. Check total balance. Retry victim safely or reset data for another run.

Now begin two transactions that execute these locks first:
~~~sql
SELECT id FROM accounts WHERE id=1 FOR UPDATE;
SELECT id FROM accounts WHERE id=2 FOR UPDATE;
~~~
Use ascending order in both sessions and apply each transfer only after acquiring both locks. One may wait, but it cannot form the two-resource cycle shown earlier. In production verify row existence, funds and idempotency, and don't run experiments on live accounts.

## Exercises

1. Give an ordinary wait that is not a deadlock.
2. Draw a wait-for cycle among T1, T2 and T3.
3. If T2 is aborted after debiting B, why doesn't its partial transfer persist?
4. Does consistent ordering prove an entire application will never deadlock?
5. How does an immediate retry storm worsen latency?
6. Why does a saga differ from a single ACID transaction?

## Answers

1. T1 waits for T2, which can commit independently.
2. T1 waits for T2, T2 waits for T3, T3 waits for T1.
3. PostgreSQL rolls back its uncommitted updates and releases locks.
4. No; it prevents cycles among resources that all code paths lock in that order, but other dependencies can create cycles.
5. It increases offered traffic and consumes connections during an existing bottleneck.
6. It divides work into separately committed steps and compensations; intermediate states may be visible and compensation has business-specific meaning.

## Interview practice

**What is a deadlock?** A cycle of conflicting waits. Illustrate two opposite-order transactions, then detection, rollback and safe retry.

**How do you prevent deadlocks?** Adopt consistent resource ordering, shorten transaction scope and use appropriate lock modes. Detect, log and handle any remaining errors.

**What if commit acknowledgement is lost?** The operation may already have committed. Use persistent idempotency keys, an authoritative status lookup and reconciliation before attempting another business effect.

## References

- [OpenAI case study](https://openai.com/index/scaling-postgresql/)
- [PostgreSQL explicit locking / deadlocks](https://www.postgresql.org/docs/current/explicit-locking.html#LOCKING-DEADLOCKS)
- [PostgreSQL transaction isolation](https://www.postgresql.org/docs/current/transaction-iso.html)
- [PostgreSQL SQLSTATE error codes](https://www.postgresql.org/docs/current/errcodes-appendix.html)
- [PostgreSQL PREPARE TRANSACTION](https://www.postgresql.org/docs/current/sql-prepare-transaction.html)

Next: idempotent distributed workflows, durable outbox and reconciliation.

## Downloads and creative drafts

- [Day_021_OpenAI_PostgreSQL_Deadlocks.pdf](Day_021_OpenAI_PostgreSQL_Deadlocks.pdf)
- [Exercises and answers](exercises.md) · [Interview practice](interview-questions.md) · [References](references.md)
- [Tech with Krishna storyboard, hooks and scripts](instagram/README.md)
- [Instagram_Drafts_Day_021.pdf](instagram/Instagram_Drafts_Day_021.pdf)
- [Instagram_Carousel.pptx](instagram/Instagram_Carousel.pptx) · [Instagram_Carousel.zip](instagram/Instagram_Carousel.zip)

Drafts for review only; no Instagram publishing. Carousel PNGs are 1080 × 1350, matching the nine-slide editable portrait deck. Artwork is consistent original series art; diagrams are editable slide elements.
