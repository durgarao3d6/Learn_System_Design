# Day 003 — Original study guide

> Archived from the original lesson attachment (15 pages). Prose, examples and exercises are transcribed from that attachment; formatting and page-based navigation are adapted to Markdown. Diagrams are cropped directly from the original pages, not regenerated. [Primary engineering article](https://openai.com/index/scaling-postgresql/).

<!-- Original page 1 -->

## PostgreSQL at production scale

SYSTEM DESIGN MASTERCLASS / DAY 003 / 01 DECEMBER 2026

### Protecting capacity, scaling replicas and changing schemas safely

The final chapter of our OpenAI case study. You already learned how SQL, indexes, transactions, MVCC (multiversion concurrency control), connection pooling and caching work. Today we connect those ideas to the remaining sections of the real engineering article.

![Original page 1, figure 1](diagrams/figure-01.png)

**Figure text:** Application traffic · Admission control Cache · Primary / replicas

Conceptual learning map, not a disclosed production topology.

### Primary reading

Scaling PostgreSQL to power 800 million ChatGPT users Bohan Zhang | OpenAI Engineering | January 22, 2026 [1] ([link](https://openai.com/index/scaling-postgresql/))

Suggested study time: 45–70 minutes including original reading and exercises. All worked numbers are hypothetical unless explicitly attributed to [1]. The article describes its publication-time state, not a verified December deployment inventory.



<!-- Original page 2 -->

## Study map

![Original page 2, figure 2](diagrams/figure-02.png)

**Figure text:** Page Learning activity

3 | Cache misses and coordination

4 | Source analysis: Caching

5 | Replication trees and failure

6 | Source analysis: Scaling read replicas

7 | Admission control and retries

8 | Source analysis: Rate limit

9 | Schema changes and backfills

10 | Source analysis: Schema Management

11 | Results and the road ahead

12 | Architecture synthesis and coverage

13 | Practical lab

14 | Knowledge check and interview practice

15 | Answers and reading references

### Recall before reading

A primary accepts writes. Replicas replay changes and may lag. An index speeds selected reads but costs maintenance. MVCC preserves row versions for concurrent transactions; long-lived snapshots can delay cleanup. A pool reuses connections, but cannot make expensive SQL cheap. These ideas are the prerequisites for today.



<!-- Original page 3 -->

## 1 / Cache misses and coordination

A cache is a fast store for reusable results. A key identifies an item, such as profile:42. A hit returns the stored value; a miss requires obtaining it from the authoritative store. A time to live (TTL) determines when an entry expires. Expiration does not mean the database lost the value.

### Why a small hit-rate change matters

![Original page 3, figure 3](diagrams/figure-03.png)

**Figure text:** Incoming lookups/s Hit rate Database misses/s

20,000 | 99% | 200

20,000 | 95% | 1,000

20,000 | 80% | 4,000

The last row sends twenty times as much work to the database as the first. A database provisioned for ordinary cache misses may not have enough capacity to absorb that surge.

### Coalescing requests

Imagine 100 requests for the same expired key. Without coordination each can start its own query. With a per-key lock, one caller fetches and stores the result; others wait and reuse it. A lease is a time-limited claim to perform that work. Expiration helps recover if the owner crashes, but can allow duplicate fetches if the owner is merely slow. Use bounded waits, safe ownership checks and a fallback policy. Distinct missing keys still require distinct work.



<!-- Original page 4 -->

## 2 / Caching: the actual case study

SOURCE CHECKPOINT [1] | Caching | Read the named section in the original article. ([link](https://openai.com/index/scaling-postgresql/#caching))

Reported finding [1]. OpenAI uses per-key cache locking and leasing to suppress duplicate database reads during miss bursts.

![Original page 4, figure 4](diagrams/figure-04.png)

**Figure text:** 100 requests for key K · One fetch owner 99 waiting callers · Cache repopulated · All callers receive result

Illustrative same-key request flow; the article does not specify lock implementation or wait policy.

### Analyze the engineering decision

The important insight is that the database sees work, not user intent. A hundred requests for identical information are logically redundant. Coordinating them removes work before it reaches the scarce resource. This differs from adding replicas, which increases capacity but still performs the redundant queries.

A global lock would serialize unrelated keys, making one slow fetch block everyone. A per-key lock limits contention to requests that can share a result. A widespread cache outage or many distinct missing keys can still overwhelm the database; this is why admission control is complementary rather than optional.

### Reading checkpoint

Read the source section now. Explain why a cache can improve normal performance while increasing dependence on the cache layer. Identify which details the article does not disclose: cache product, TTL, lock expiry, fallback and consistency rules.



<!-- Original page 5 -->

## 3 / Replication trees and failure

Write-ahead logging (WAL) records changes needed for recovery and physical replication. A replica receives and replays these records. Lag measures how far the replica is behind; it can be measured in bytes or time. A primary that sends the same stream to many replicas pays repeated network and processing costs.

![Original page 5, figure 5](diagrams/figure-05.png)

**Figure text:** Primary · Replica A Replica B Replica C

Direct replication: the primary sends to each replica.

![Original page 5, figure 6](diagrams/figure-06.png)

**Figure text:** Primary · Relay A Relay B · Downstream replicas

Cascading replication: intermediate replicas forward WAL. Simplified tree.

### Worked example

If WAL generation is 8 MB/s and 48 replicas receive it directly, the primary sends roughly 384 MB/s. With six direct relays, primary egress becomes 48 MB/s, excluding protocol overhead. The downstream network still carries the remaining traffic; the work is redistributed, not eliminated.

If a relay fails, its children need a new upstream source. They must catch up safely and may lag during recovery. More hops can also increase delay.



<!-- Original page 6 -->

## 4 / Scaling read replicas: the actual case study

SOURCE CHECKPOINT [1] | Scaling read replicas | Read the named section in the original article. ([link](https://openai.com/index/scaling-postgresql/#scaling-read-replicas))

Reported state [1]. Nearly 50 replicas receive WAL directly. Cascading replication was being tested with Azure, not yet deployed; it could support over 100 replicas.

### Why this is not simply another load balancer

A load balancer distributes independent requests. Replication must deliver ordered changes to every copy that needs them. Adding a replica therefore increases the work of distributing the change stream. Cascading changes who sends the stream, without changing the single-writer rule.

### Design review: what must be tested?

Imagine relay A stops responding. Its downstream replicas may still serve old data. A controller needs to detect the failure, determine a safe new upstream, reconnect replicas, monitor replay progress and avoid routing freshness-sensitive reads to lagging nodes. During primary promotion, the tree must also follow the new authoritative history. These are general design considerations, not disclosed OpenAI implementation details.

The alternative of retaining direct replication is operationally simpler while bandwidth and CPU headroom remain sufficient. A tree is worthwhile only when the capacity benefit outweighs extra failure modes and maintenance complexity.

### Reading checkpoint

Read the section and identify the distinction between the architecture described as operating and the one described as under test. Do not present a projected replica count as an achieved result.



<!-- Original page 7 -->

## 5 / Admission control and retries

Rate limiting restricts how much work may enter a system over time. Load shedding deliberately rejects or defers work when resources are scarce. Both protect useful throughput: accepting every request is not helpful if none finishes on time.

### A token bucket mental model

Imagine a bucket with 100 tokens and a refill rate of 50 tokens per second. Each admitted request consumes one token. A burst of 100 can pass immediately; after that, the sustained admission rate is about 50 per second. A larger bucket permits larger bursts, not a higher long-term rate.

### Retries need a budget

A retry is another attempt after a failure. Exponential backoff increases the wait between attempts; jitter adds randomness so clients do not all retry together. A retry budget caps the extra work. A timeout does not guarantee the original operation stopped, so retrying a write also requires attention to idempotency: repeating the operation must not create an unintended second effect.

![Original page 7, figure 7](diagrams/figure-07.png)

**Figure text:** Example (per second) No protection Admission limit

Original demand | 1,200 | 1,200

Retry attempts | 600 | 600

Admitted work | 1,800 | 900

Capacity | 1,000 | 1,000

The protected system rejects or defers 900 attempts but keeps admitted work below capacity. This simplified example ignores queues, changing service times and prioritization.



<!-- Original page 8 -->

## 6 / Rate limit: the actual case study

SOURCE CHECKPOINT [1] | Rate limit | Read the named section in the original article. ([link](https://openai.com/index/scaling-postgresql/#rate-limit))

Reported approach [1]. OpenAI limits traffic at application, pooler, proxy and query layers; its object-relational mapping (ORM) layer can block query digests.

### Why several layers?

An application knows the user-facing operation and its priority. A pooler sees connection demand. A proxy can enforce shared admission policies. A query layer can recognize expensive SQL patterns even when many endpoints generate them. These are general reasons for layered protection, not a description of the exact OpenAI policy configuration.

![Original page 8, figure 8](diagrams/figure-08.png)

**Figure text:** Application admission · Connection / proxy controls · Query-pattern controls · Database

Conceptual layers; ordering and thresholds are illustrative.

A query digest is a normalized identifier for a query pattern. For example, two lookups differing only in user ID can share a digest. Blocking a digest can stop a harmful pattern without rejecting every request to the product. The cost is that legitimate requests using the same pattern can also fail. Operators need a rollback path, monitoring and an understanding of dependencies.

### Reading checkpoint

Read the source section and ask why limiting only HTTP requests may be insufficient when one endpoint generates many SQL queries or unusually expensive queries.



<!-- Original page 9 -->

## 7 / Schema changes and backfills

A schema defines tables, columns, types and constraints. Changing it can be inexpensive metadata work or a costly rewrite of stored rows. A rewrite may consume CPU, disk input/output, WAL bandwidth and locks. A lock coordinates access so incompatible operations do not interfere. Even a quick change can wait behind another transaction and then block later requests.

### Safe evolution: expand, migrate, contract

Suppose you need a new status column. First add a compatible column. Deploy code that understands both old and new representations. Populate existing rows in small batches, checking load and lag. Verify correctness before switching reads and eventually removing the old representation. This is a general migration pattern, not a disclosed OpenAI workflow.

### Worked backfill

A table has 60 million rows. At 100 updates per second, the idealized backfill takes 600,000 seconds, or 6.94 days. At 1,000 per second it takes 16.7 hours, but generates ten times the update rate. Choose a rate using spare capacity, not the fastest possible completion time.

Concurrent index creation reduces blocking of normal writes compared with ordinary index creation, but still consumes resources and can take longer. PostgreSQL restrictions and failure handling matter; consult the documentation before using it.



<!-- Original page 10 -->

## 8 / Schema Management: the actual case study

SOURCE CHECKPOINT [1] | Schema Management | Read the named section in the original article. ([link](https://openai.com/index/scaling-postgresql/#schema-management))

Reported policy [1]. Lightweight changes only; five-second schema-change timeout; concurrent index operations permitted; no new tables in this deployment. Backfills are throttled.

### Why a timeout is a safety mechanism

A migration that waits for a lock can become an unexpected source of queueing. A short timeout bounds some exposure to this risk, but the article does not identify the exact PostgreSQL timeout setting. Do not assume that it is specifically lock_timeout or statement_timeout.

### Why new tables are a strategic decision

A database can be healthy today yet have a limited future write budget. Directing new workloads elsewhere prevents new dependencies from accumulating on the same writer. It also avoids forcing a risky all-at-once migration of existing workloads. The trade-off is more systems to operate, potentially more complex application logic and different consistency guarantees.

### Reading checkpoint

Read the source section. Identify which changes are allowed and which are avoided. Explain why a backfill lasting a week can be a better engineering outcome than a migration that completes quickly but degrades the live service.



<!-- Original page 11 -->

## 9 / Results and the road ahead

SOURCE CHECKPOINT [1] | Results and the road ahead | Read the named section in the original article. ([link](https://openai.com/index/scaling-postgresql/#results-and-the-road-ahead))

![Original page 11, figure 9](diagrams/figure-09.png)

**Figure text:** Reported at publication [1] Interpretation

Millions of QPS | Aggregate read-heavy workload; not simultaneous users.

Near-zero replica lag | Qualitative report, not a precise maximum.

Low double-digit ms p99 client latency | Tail latency; not average or end-to-end ChatGPT response | time.

Five-nines availability | Measurement denominator not disclosed.

One SEV-0 in preceding 12 months | ImageGen launch: writes rose over 10x; over 100 million | signups in a week.

### Understanding p99

Sort 100 request latencies from smallest to largest. The 99th percentile is near the 99th observation, depending on the quantile convention. A low average can hide a small group of extremely slow requests. Tail latency matters because users experience individual requests, not averages.

### Future direction

The article describes continued write-workload migration and exploration of distributed alternatives. Do not infer that PostgreSQL sharding or cascading replication has since been deployed. The evidence here is the January article, not a live architecture audit.



<!-- Original page 12 -->

## 10 / Put the architecture together

![Original page 12, figure 10](diagrams/figure-10.png)

**Figure text:** Application requests · Cache / admission / pool · Primary + standby Read replicas Sharded systems

Conceptual synthesis of reported components; routing and placement are not a disclosed topology.

For a typical eligible read, check a cache, coordinate a miss, obtain a pooled connection and route to an appropriate replica. For a write, use the authoritative primary or the separate system owning that workload. These are illustrative flows. When a burst arrives, protect capacity before queues and retries amplify it. When a replica fails, spare capacity matters; when the primary fails, safe promotion matters.

### Article coverage across the series

![Original page 12, figure 11](diagrams/figure-11.png)

**Figure text:** Original sections Lesson

Introduction | Day 1

Cracks in our initial design; Scaling PostgreSQL to millions of QPS; Reducing load on the primary; Query optimization

Day 2

Single point of failure mitigation; Workload isolation; Connection pooling | Day 2

Caching; Scaling read replicas; Rate limit; Schema Management; Results and the road ahead

Day 3

The central design lesson is to remove unnecessary work, isolate remaining work and protect the scarce resource before introducing a more complex distributed architecture.



<!-- Original page 13 -->

## 11 / Practical lab: simulate a cache storm

Use Python 3 locally. This small deterministic model compares database fetches for a burst of requests. It is not a concurrency benchmark and does not implement distributed locks.

```
from collections import Counter
keys = ['profile:42'] * 100 + ['profile:99'] * 20
counts = Counter(keys)
print('Uncoordinated fetches:', len(keys))
print('Coalesced fetches:', len(counts))
```

```
for hit_rate in (0.99, 0.95, 0.80):
    misses = round(20000 * (1 - hit_rate))
    print(hit_rate, misses)
```

```
for replicas in (6, 48):
    print('Primary WAL MB/s:', 8 * replicas)
```

### Extend the model

Replace the repeated keys with 120 distinct keys. Explain why coalescing no longer reduces the number of fetches. Add a capacity limit of 50 fetches per second and decide which requests should wait or fail. Consider how you would measure cache hits, database fetches, rejected requests and latency in a real service.

### Migration exercise

Calculate a safe backfill duration for 12 million rows at 50, 100 and 200 updates per second. Write down which production metrics you would monitor before increasing the rate.



<!-- Original page 14 -->

## 12 / Knowledge check

Answer in your own words before turning the page.

1. At 20,000 lookups/s, why does a hit-rate drop from 99% to 95% increase database demand fivefold?

2. Why does per-key locking not solve a burst of distinct missing keys?

3. What happens to primary WAL egress when 48 direct replicas are replaced by six direct relays?

4. Why can a relay failure affect multiple downstream replicas?

5. Why might a query digest block be more targeted than a global request limit?

6. Why is a fast schema migration not always a safe migration?

7. Which reported metrics are publication-time results, and which replication improvement was still being tested?

### Interview practice

A. Design a cache layer that survives a popular key expiring during peak traffic.

B. Your database has spare read CPU but the primary network is saturated by replication. What would you investigate?

C. How would you migrate a large table without disrupting normal traffic?



<!-- Original page 15 -->

## 13 / Answers and reading references

1. Misses rise from 200 to 1,000 per second. The miss fraction, not the hit fraction, determines database demand.

2. Each distinct key still requires its own fetch. Use admission controls and capacity planning as well.

3. At 8 MB/s per stream, egress falls from 384 to 48 MB/s; downstream relays carry the remaining streams.

4. Children depend on that relay for changes and must reconnect and catch up if it fails.

5. It can isolate a costly SQL pattern while leaving unrelated requests available.

6. Locks, rewrites and WAL generation can interfere with live traffic.

7. The reported throughput, latency and availability are January results; cascading replication was under test.

### Interview answers

A. Coalesce same-key misses, use bounded leases and waits, stagger expirations where appropriate, and protect the database with admission limits. Decide how stale data may be and monitor miss bursts.

B. Measure WAL generation, network egress, replay lag and CPU. Evaluate a relay tree against failover complexity; test before rollout.

C. Use compatible incremental changes, throttled batches, monitoring and a rollback plan. Validate data and avoid unnecessary rewrites.

### References

[1] Bohan Zhang, OpenAI Engineering, 22 January 2026. Original article. Full article reviewed for this lesson. ([link](https://openai.com/index/scaling-postgresql/))

[2] Optional pre-reading: PostgreSQL streaming and cascading replication; CREATE INDEX; ALTER TABLE. Documentation links are supplementary reading pointers. ([link](https://www.postgresql.org/docs/current/warm-standby.html)) ([link](https://www.postgresql.org/docs/current/sql-createindex.html)) ([link](https://www.postgresql.org/docs/current/sql-altertable.html))

Case study complete. Next lesson can move to a different company and domain.


