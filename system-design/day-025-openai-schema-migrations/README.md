# Day 025 — OpenAI PostgreSQL: Safe schema migrations and backfills

24 December 2026 | Beginner–intermediate | 60 minutes

**Recovery edition:** The original scheduled response is available only through the start of chapter 6. Chapters 1–5 and the opening of chapter 6 are preserved in substance, with interactive diagrams converted to portable Markdown and static worked examples. The remaining sections are newly completed from the original source and PostgreSQL documentation. This is not a complete verbatim transcript.

**Original engineering article:** [Scaling PostgreSQL to power 800 million ChatGPT users](https://openai.com/index/scaling-postgresql/)

**Author:** Bohan Zhang, OpenAI Engineering  
**Published:** January 22, 2026

## Table of contents

| Chapter | Topic |
|---|---|
| 1 | Database schemas |
| 2 | DDL and DML |
| 3 | Database locks |
| 4 | Table rewrites |
| 5 | Backfilling existing data |
| 6 | Expand–migrate–contract |
| 7 | Concurrent index creation |
| 8 | OpenAI's engineering decisions |
| 9 | Practical exercises and answers |
| 10 | Interview preparation |

## 1. What is a database schema?

Imagine you are building an online learning platform. Your database stores students, courses and their progress.

A schema defines the structure of this information, including table names, columns, data types, constraints and relationships.

```mermaid
flowchart TD
 S[students: student_id PK, name, email] --> P[course_progress: student_id FK, course_id FK, progress_percent]
 C[courses: course_id PK, title, description] --> P
```
PK = primary key; FK = foreign key.

Initially, the platform only tracks how much of a course a student has completed.

Later, the product manager requests a new feature: remember when each student last accessed a course.

You might introduce a new column called `last_accessed_at`.

```sql
ALTER TABLE course_progress
ADD COLUMN last_accessed_at TIMESTAMPTZ;
```

This is a **schema migration**.

The SQL statement is simple. Executing it safely against a heavily used production database is the difficult part.

## 2. DDL versus DML

SQL commands can be classified according to what they change.

| Category | Meaning | Examples |
|---|---|---|
| DDL | Data Definition Language | CREATE, ALTER, DROP |
| DML | Data Manipulation Language | INSERT, UPDATE, DELETE |
| DQL | Data Query Language | SELECT |

DDL changes database structure. DML changes stored records.

For example:

```sql
ALTER TABLE students
ADD COLUMN country TEXT;
```

This changes the table definition.

```sql
UPDATE students
SET country = 'India'
WHERE student_id = 101;
```

This changes the contents of a particular record.

Both operations can affect production performance, but their locking and resource requirements differ.

## 3. Why database locks matter

A database must coordinate concurrent operations.

Suppose one transaction reads a table while another transaction attempts to change its structure. PostgreSQL needs rules that prevent incompatible operations from interfering with each other.

These rules are enforced through locks.

A schema operation such as many forms of `ALTER TABLE` requires an `ACCESS EXCLUSIVE` lock. This conflicts even with ordinary table reads.

```mermaid
flowchart TD
 T[Existing transaction holds table lock] --> M[Migration waits for exclusive lock]
 M --> Q[Later requests may wait behind migration]
```
Illustrative lock queue.

### The hidden danger

A migration might require only milliseconds of execution after obtaining its lock, but spend much longer waiting to acquire that lock.

While it waits, incompatible requests may accumulate behind it.

This connects directly to Day 024:

Lock contention increases latency. Increased latency causes timeouts. Timeouts can trigger retries. Retries increase database pressure.

A tiny schema change can therefore initiate a much larger reliability problem.

## 4. What is a table rewrite?

PostgreSQL stores rows in physical data pages.

Some schema changes require existing rows to be physically rewritten. Others primarily change metadata, which describes the table's structure.

For example, adding a nullable column without a default is generally a lightweight metadata operation. Changing a column's type can require rewriting the table, depending on the conversion.

Metadata change: table definition changes while existing data pages remain. Table rewrite: old physical rows are read and new versions written; duration depends on the operation.

```mermaid
flowchart TD
 A[Old table] --> B[Metadata only: same data pages]
 A --> C[Rewrite: copy physical rows]
 C --> D[New table storage]
```

### Worked example

Suppose a fictional production table contains 500 GB of data, and the effective rewrite rate is 100 MB per second.

Using decimal storage units:

500,000 MB / 100 MB/s = 5,000 seconds.

That is approximately **83 minutes**.

Actual duration depends on storage performance, indexes, concurrent activity, logging and the operation being performed.

The calculation is illustrative, not an OpenAI production measurement.

## 5. What is backfilling?

Adding a new column does not necessarily populate meaningful values for existing records.

Imagine this table:

| Student | Progress | Status |
|---|---:|---|
| 101 | 100% | NULL |
| 102 | 60% | NULL |
| 103 | 0% | NULL |

You want to populate the new `status` column.

```sql
UPDATE course_progress
SET status = CASE
    WHEN progress_percent = 100
        THEN 'completed'
    ELSE 'in_progress'
END
WHERE status IS NULL;
```

This process is called **backfilling**.

On a small table, it may be harmless. On a table containing hundreds of millions of rows, it can generate significant CPU, disk, transaction log and replication activity.

### Why PostgreSQL updates are expensive

PostgreSQL uses MVCC — Multiversion Concurrency Control.

Updating a row generally creates a new row version. Older versions remain until they can be safely cleaned up.

```mermaid
flowchart TD
 A[Old row: progress 100, status NULL] --> B[UPDATE creates new row version]
 B --> C[New row: status completed]
 B --> D[WAL and eventual vacuum cleanup]
```
Existing snapshots may still see the old version.

A large backfill can create dead tuples, increase table size, consume write-ahead log bandwidth and increase replica lag.

This is why migration speed must be controlled.

### Worked example: backfill duration

Assume 100 million rows require updating.

| Rate (rows/s) | Ideal duration (hours) |
|---:|---:|
| 500 | 55.56 |
| 1,000 | 27.78 |
| 2,000 | 13.89 |
| 5,000 | 5.56 |

A faster backfill finishes sooner but may leave less capacity for users.

The correct speed depends on measured production headroom, not simply the maximum speed the migration worker can achieve.

## 6. Expand–migrate–contract

This is a widely used pattern for evolving schemas while maintaining compatibility with existing application versions.

Suppose Arjun needs to replace a column called `full_name` with `display_name`.

Deleting the original column immediately could break application instances that still depend on it.

Instead, make the transition gradually.


### Recovery continuation (newly written)

```mermaid
flowchart TD
 A[Expand: add nullable display_name] --> B[Migrate: compatible writes and reads]
 B --> C[Backfill old rows in batches]
 C --> D[Validate completeness and correctness]
 D --> E[Switch reads; remove old writers]
 E --> F[Contract: drop full_name after rollback window]
```

**Expand.** Add a nullable column using a lightweight change, after verifying the exact server version and operation. Old application instances continue reading and writing the old column.

**Migrate.** Deploy compatible code that writes both representations in the same transaction; until all old writers are gone, establish which representation is authoritative. A reader can fall back to the old field. A backfill must not overwrite a newer value. Use a deterministic transformation, a conditional update, and a reconciliation pass to catch writes by old instances. Do not assume a fallback alone guarantees consistency.

**Contract.** Once all old versions, background jobs, consumers and reports stop depending on the old field, switch read traffic and remove the old write path. A later lightweight drop may still need a conflicting lock. Keep the old column during the rollback window. Dropping data is not a reversible application rollback.

### Worked implementation (illustrative, test in staging)

Assume each row has a stable indexed numeric primary key called id. The new column initially contains NULL; a NULL currently means not migrated, and full_name is non-null. Deploy compatible writers before the job.

```sql
BEGIN;
SET LOCAL lock_timeout = '1s';
SET LOCAL statement_timeout = '5s';
ALTER TABLE students ADD COLUMN display_name TEXT;
COMMIT;
```

These sample settings are not OpenAI configuration. A lock timeout governs time waiting for locks; a statement timeout covers statement execution including waiting. On timeout, roll back the transaction and investigate rather than immediately hammering the lock queue.

Process a bounded key range per transaction. An external worker records its durable progress after commit and pauses between batches:

```sql
UPDATE students
SET display_name = full_name
WHERE id > :lower_id
  AND id <= :upper_id
  AND display_name IS NULL;
```

The placeholders denote bindings in application code. Pick small ranges using the index, check actual query plans, and verify row counts. The conditional predicate helps retries avoid repeating finished updates; it does not fix races from old writers or changes to full_name. Reconcile after the last old writer drains. A migration job should use checkpoints, adaptive throttling, and a kill switch. Do not continuously run a large COUNT(*) on a hot table; validate with staged targeted checks and controlled scans.

Consider a 100-million-row job at 1,000 rows/s: 27.78 ideal hours. If the live workload consumes available headroom and workers idle half the time, it needs roughly 55.56 hours. If you choose 500-row batches with one batch per second, that is 500 rows/s, provided each finishes before the next start. A rate limit on rows is only a proxy for actual load: row widths, indexes and update patterns change WAL and I/O cost.

### A safe failure and recovery sequence

A transaction holding an incompatible lock delays the schema operation. The migration times out, rolls back, and retries later after operators verify lock holders and the live application's performance. If a backfill saturates disk or creates replica lag, pause it. Existing writes and reads still use the compatible schema. After recovery, resume from the last committed checkpoint with a lower budget and a reconciliation pass.

```mermaid
flowchart TD
 U[Live user writes] --> P[Primary PostgreSQL]
 W[Checkpointed backfill worker] --> G[Rate limit and pause control]
 G --> P
 P --> R[WAL and read replicas]
 R --> M[Monitor lag]
 P --> M
 M --> G
```

The diagram is an instructional design, not the company's undisclosed topology. Observe p95/p99 latency, lock waits, CPU, disk throughput, WAL volume, replica lag, errors and progress. Define stop conditions before starting. Favor a reliable, slower completion over a deadline that risks production.

## 7. Concurrent index creation

An index is a separate structure that helps locate records without scanning every row. Creating an ordinary index on a large table can prevent concurrent writes while it builds. PostgreSQL offers concurrent index creation, which allows ordinary reads and writes to continue during the build, but needs more work and can wait for old transactions. It cannot run inside an explicit transaction block. If it fails, inspect whether an invalid index remains and clean it up safely before retrying [2].

```sql
CREATE INDEX CONCURRENTLY students_display_name_idx
ON students (display_name);
```

Only create an index if the workload benefits. Every extra index costs storage and can increase write work. Even a concurrent build consumes CPU, memory, I/O and WAL; it does not mean risk-free or instant. Test on a representative dataset, monitor progress, and avoid simultaneously running other heavy jobs. PostgreSQL has operation-specific restrictions, so consult the version-matched docs.

## 8. OpenAI's engineering decisions: source walkthrough

Read the original article in its contents navigation. The following is a focused continuation of Day 024, emphasizing the source's actual headings in order.

### Cracks in our initial design

**Reported:** write-heavy traffic strains PostgreSQL's MVCC, and overload can feed retries [1].

**Reasoning:** A backfill may look like background maintenance to an application team, but the database sees updates just like foreground requests. Old row versions and index work make the cost of updating data greater than the logical size of the changed field. Load does not disappear when an API caller stops waiting.

### Scaling PostgreSQL to millions of QPS

**Reported:** OpenAI retained a single PostgreSQL writer and moved appropriate write-intensive workloads to partitioned systems such as Cosmos DB [1].

**Reasoning:** Horizontal partitioning divides the write burden but introduces cross-partition coordination, key choice, and migration complexity. A one-writer design simplifies some consistency concerns while bounding write capacity. Do not draw a replica as a second independent writer. This distinction explains why protecting the primary matters more than simply adding read replicas.

### Reducing load on the primary

**Reported:** migration jobs that fill existing fields operate under explicit rate limits [1].

**Reading checkpoint:** Why can an internal batch job degrade an external API? Trace how it shares CPU, WAL, storage and locks with user traffic. Compare the ideal job duration above with a job that pauses when latency increases. Completion is a controllable objective; the customer-facing latency budget is a constraint.

### Query optimization, single point of failure mitigation, workload isolation, connection pooling, caching, scaling read replicas, rate limit

These headings were studied in previous lessons. Reconnect them here: cheaper SQL frees capacity for migration; a promoted primary may have different available headroom; a dedicated worker does not eliminate shared database contention; pool limits prevent open connections from growing without bound; a cache outage increases read pressure; replication must absorb the migration's WAL; rate limits prevent repeated retries from amplifying a slow operation. These are general implications rather than an assertion that OpenAI uses the illustrative migration worker.

### Schema Management

**Article fact:** OpenAI permits limited changes to existing tables that avoid rewriting their contents; schema operations have a five-second timeout. Indexes may be added or removed concurrently. Additional tables belong in other sharded stores, and throttled backfills can exceed a week [1].

**Design decision:** This policy favors predictable operations over unrestricted SQL features. An apparently quick type change can cause a physical rewrite. Even metadata-only DDL still needs the appropriate lock, so a timeout helps bound waiting and execution. The blog does not state whether its five-second control is a PostgreSQL statement timeout, lock timeout, or external mechanism. Do not infer a specific configuration. Nor does it disclose batch sizes, adaptive controls, schema registry or exact backfill algorithms. Our migration design is one possible implementation, not a claim about theirs.

**Alternatives and trade-offs:** A maintenance window simplifies coordination but interrupts service. A single massive UPDATE is operationally simple but consumes large resources and may take a long time to rollback or clean up. A staged migration requires temporary compatibility logic, duplicate storage and careful validation; it preserves a path to roll back applications before destructive changes. Sharding a new workload changes the data model and operating cost; it is not a universal replacement for relational operations.

### Results and the road ahead

The reported performance and availability improvements concern the entire PostgreSQL effort, not migrations alone. The source describes further offloading of write-intensive workloads and ongoing testing of replication improvements [1]. No isolated schema-migration availability or completion-rate metric is published.

**Reading checkpoint:** Reopen [the original article](https://openai.com/index/scaling-postgresql/) and find Schema Management and Reducing load on the primary. Explain which decisions are deployed, and which of our safeguards are examples that the source does not specify.

## 9. Practical exercise

1. A hypothetical table is 500 GB. At 100 MB/s, what ideal rewrite duration do you calculate? Why is this not an outage estimate?
2. A backfill has 100 million rows and a 1,000 rows/s budget. How much ideal time is needed? What if half the wall-clock time is paused?
3. Draw the lock wait chain for a long read, a waiting exclusive migration, and a new read. Why may the new read wait?
4. Your old application writes full_name after your backfill copied it into display_name. What goes wrong and how would you reconcile?
5. A concurrent index build causes high replica lag. Name two actions and one important limitation.
6. Explain when to remove the old schema after a compatibility rollout.

## Answers

1. 5,000 seconds, or 83.33 minutes. This assumes constant effective throughput, decimal units, no contention, and ignores lock acquisition, logging, indexing, and cleanup. It cannot establish actual downtime.
2. 27.78 hours ideally, or 55.56 hours at 50% active time. Real inputs need measurement.
3. A long transaction holds a conflicting lock; the exclusive request waits; new conflicting requests may queue behind it. Bound acquisition time, limit retry rate and investigate the holder.
4. The new field may become stale. Keep old field authoritative until all legacy writers drain, atomically dual-write in compatible code where possible, reconcile correctly against the authoritative representation and validate before switching reads.
5. Pause other background jobs and/or cancel the build if necessary, while measuring live workload and replication. A failed concurrent index build may leave an invalid index; inspect it and use the appropriate cleanup procedure.
6. Only after dependencies and old writers have drained, correctness is validated, and the rollback window is closed. Destructive removal has different recovery implications from rolling back code.

## 10. Interview preparation

**Q1: Why can adding a nullable column still cause an outage?** The change may be metadata-only but still require a strong table lock. A long transaction can delay it; queued work can amplify latency. Protect acquisition with bounded timeouts and monitor locks.

**Q2: How do you backfill 100 million rows safely?** Separate the schema change from data migration, use compatibility code and a monitored checkpointed worker. Commit small indexed ranges, throttle based on production capacity, retry conditionally, reconcile concurrent writes and validate before cutover.

**Q3: What is the trade-off of CREATE INDEX CONCURRENTLY?** It permits ordinary writes during the build, but takes extra work, may wait on transactions, still consumes resources, and has failure cleanup requirements. It is not equivalent to a lock-free operation.

## References

[1] Bohan Zhang, OpenAI Engineering, 22 January 2026. [Scaling PostgreSQL to power 800 million ChatGPT users](https://openai.com/index/scaling-postgresql/). Focus: Reducing load on the primary; Schema Management; Results and the road ahead.

[2] PostgreSQL documentation: [CREATE INDEX](https://www.postgresql.org/docs/current/sql-createindex.html).

[3] PostgreSQL documentation: [ALTER TABLE](https://www.postgresql.org/docs/current/sql-altertable.html).

[4] PostgreSQL documentation: [Explicit locking](https://www.postgresql.org/docs/current/explicit-locking.html).

Next lesson: observability and operational signals for a database under load.


## Tech with Krishna

# Tech with Krishna — Day 025

**Recovery edition; original scheduled Instagram section unavailable.** Fictional learning-platform story for review only. Audience: freshers, students and interview candidates. Outcome: explain why production migrations need compatibility, bounded locks and throttled backfills. Framework: problem, agitation, solution.

## Five hooks

- Can one SQL command stop an app?
- Why can a simple database change slow everyone down?
- What if your overnight update takes a week?
- How do you change a database while people use it?
- Why does adding a column need a rollback plan?

Selected: **Can one SQL command stop an app?** It connects a simple instruction to a surprising production consequence without promising that every schema change causes an outage.

Art: 1080 × 1350, midnight indigo #101638, peacock teal #45D6C2, warm gold #FFD16B, ivory #FFF8E8. Reuse the original series Arjun and Krishna artwork for consistency. No invented Krishna dialogue. Narrator explains the technical content.

## Carousel

### Slide 1 — Can one SQL command stop an app?

Copy: Arjun must add display names to a busy learning platform. Why not change every record tonight?

Highlight: Can one SQL command stop an app?

Layout: Arjun at laptop with Krishna as compassionate visual mentor; original miniature art.

### Slide 2 — Arjun's first design

Copy: Change the column. Update every existing student in one giant transaction.

Highlight: One large migration

Layout: Editable native diagram. Schema change → Update every row → Commit. Parallel choices only where indicated.

### Slide 3 — Students cannot load courses

Copy: A waiting schema lock may delay new queries. A huge backfill can also consume database capacity.

Highlight: Latency and timeouts

Layout: Editable native diagram. Long transaction holds lock → Migration waits → New queries may queue. Parallel choices only where indicated.

### Slide 4 — Arjun is confused

Copy: The SQL was simple. Why did the app slow down? Krishna guides him to think about shared resources.

Highlight: Arjun is confused

Layout: Krishna portrait; narrator-led guidance.

### Slide 5 — Renovating a busy library

Copy: Close every shelf at once, or move books in small sections while readers keep using the library?

Highlight: Keep the service usable

Layout: Editable native diagram. Old shelf remains usable → Move one batch → Check progress. Parallel choices only where indicated.

### Slide 6 — Expand, then migrate

Copy: Add the new field. Deploy compatible code. Copy old values in small monitored batches.

Highlight: Expand → migrate

Layout: Editable native diagram. Add nullable display_name → Compatible writes + reads → Throttled backfill. Parallel choices only where indicated.

### Slide 7 — When should the job pause?

Copy: If latency or replica lag rises, pause. Resume from a checkpoint when capacity returns.

Highlight: Protect foreground traffic

Layout: Editable native diagram. Check production health → Healthy: run batch | Saturated: pause. Parallel choices only where indicated.

### Slide 8 — Arjun's revised design

Copy: Validate data after old writers drain. Switch reads. Remove the old field only after the rollback window.

Highlight: Safe cutover

Layout: Editable native diagram. Reconcile and validate → Switch reads → Contract later. Parallel choices only where indicated.

### Slide 9 — Arjun asks you

Copy: If a backfill can finish tonight but slows every student's request, would you choose speed or stability?

Highlight: What would you monitor?

Layout: Arjun portrait with audience question.

## Reel (55 seconds)

- 0–3s: Can one SQL command stop an app? | One SQL command? | Arjun at laptop.
- 3–12s: Arjun has to add display names while students use the platform. He plans one giant update. | One large migration | SQL and database.
- 12–22s: A schema lock may queue requests. Updating millions of rows can consume I/O and generate WAL. Students wait. | Locks and load | Lock queue.
- 22–34s: Krishna helps him think about a busy library. Move one section at a time while other readers continue. | Small batches | Library analogy.
- 34–48s: Arjun adds a compatible field, backfills slowly, checks latency and replica lag, then validates and switches reads. | Expand, migrate, contract | Flow diagram.
- 48–55s: Would you finish quickly or protect students' requests? What would you monitor? | Your decision | Arjun.

## Stories

Poll: One giant UPDATE or small monitored batches? Explain: small batches bound transaction size and provide pause points, but still need concurrency control.

Quiz: Which is true about metadata-only changes? A) Never take locks. B) May still need a conflicting lock. Answer B.

Prediction: Backfill 100 million rows at 1,000 rows/s, paused half the time. Answer about 55.56 hours under the stated simplified assumptions.

## Accuracy and next episode

This is a fictional scenario, not an OpenAI incident. Metadata-only operations may still take locks. Concurrent index builds consume resources. A fallback read alone does not reconcile old writers. The source does not disclose OpenAI's timeout mechanism or backfill rates. Next: database observability.


## Downloadable lesson and Instagram drafts

- [Day_025_OpenAI_PostgreSQL_Schema_Migrations_and_Backfills.pdf](Day_025_OpenAI_PostgreSQL_Schema_Migrations_and_Backfills.pdf)
- [Instagram_Drafts_Day_025.pdf](instagram/Instagram_Drafts_Day_025.pdf)
- [Instagram_Carousel.pptx](instagram/Instagram_Carousel.pptx)
- [Instagram_Carousel.zip](instagram/Instagram_Carousel.zip)
