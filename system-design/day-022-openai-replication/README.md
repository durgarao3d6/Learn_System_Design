# Day 022 — OpenAI: WAL, replica lag and cascading replication
20 December 2026 | 45–60 minutes

## Reading plan
Read the original [Scaling PostgreSQL to power 800 million ChatGPT users](https://openai.com/index/scaling-postgresql/), Bohan Zhang, January 22, 2026. Today's focus is replication capacity and correctness, building on Days 019–021. Spend 10 minutes on foundations, 15 on the worked models, 15 on the source and 15 on practice.

## 1. Why copies exist
Imagine a learning app where students read course progress much more often than they update it. One database handles every request. Adding CPU helps until the machine or budget reaches a limit. A read replica is another database instance that maintains a copy of the data and can answer suitable reads. Unlike sharding, which partitions data, replication copies it. Unlike a cache, a physical PostgreSQL replica maintains database state through recovery records, rather than independently expiring selected keys.

## 2. From commit to replay
Write-ahead logging (WAL) records changes before affected data pages need to be persisted. A commit under normal durable settings requires the relevant WAL to be flushed locally. A streaming standby receives WAL, writes it, flushes it and replays it. These are distinct stages. An asynchronous standby need not finish replay before the writer acknowledges a commit. A log sequence number (LSN) identifies a position in the WAL stream; comparing positions helps locate backlog. A byte gap is not automatically a time gap.

```mermaid
flowchart LR
  A[Write API] --> P[Primary]
  P --> W[Durable WAL]
  W --> R[Replica receives]
  R --> F[Flush]
  F --> V[Replay]
  V --> Q[Read API]
```

Illustrative flow, not OpenAI's exact topology. A synchronous replication configuration can wait for selected standby acknowledgements, with guarantees depending on configuration; waiting for remote flush is different from waiting for remote apply. The trade-off is extra latency and possible reduced write availability.

## 3. Worked example: a stale read
At time 0 a student saves progress of 80%. The primary commits. At time 20 ms a replica still shows 60%. At time 150 ms it replays the change. All numbers are fictional. A successful write followed by an older read can confuse the student without implying data loss. Route a read requiring the latest committed state to the primary, or use a validated replay-position barrier with a bounded wait and fallback. A fixed sleep is not a correctness guarantee. Reads inside a write transaction must share that transaction, not merely choose a nearby server.

## 4. Worked example: fan-out
Assume the primary generates 20 MB/s of WAL and sends an independent stream to each of 50 replicas. The idealized outgoing payload is 1,000 MB/s, or 8 Gbit/s before overhead. With five intermediate replicas each serving nine downstream replicas, the primary sends five streams: 100 MB/s, or 0.8 Gbit/s. There are still 50 links overall. The work moves rather than disappears. Relays require bandwidth, CPU and capacity; extra hops can add lag.

```mermaid
flowchart TD
  P[Primary] --> A[Relay A]
  P --> B[Relay B]
  A --> C[Reader 1]
  A --> D[Reader 2]
  B --> E[Reader 3]
  B --> F[Reader 4]
```

This small tree illustrates cascading replication, not a disclosed production deployment. If relay A fails, its descendants stop receiving new WAL through it until recovery or reparenting. They may still serve stale reads. A safe failover plan must identify the authoritative timeline, prevent two writable primaries, and ensure a replacement upstream retains the required WAL. If WAL is unavailable, rebuilding a replica may be necessary. Monitor receive, flush and replay positions, lag, retention and relay saturation. A replication slot can retain WAL and exhaust disk if a consumer stalls; configure and monitor retention.

## 5. Original article walkthrough
The following checklist follows the source order. Earlier lessons cover most prerequisites; today's deeper reasoning concerns replication. Source facts are confined to this section; the numerical models above are teaching examples.

**Cracks in our initial design** — overload and retries reinforced each other. Think about why a slow replica can redirect load to the writer and worsen a bottleneck.

**Scaling PostgreSQL to millions of QPS** — OpenAI retained one writer and moved suitable write-intensive workloads to sharded storage. Migration cost matters: changing data ownership also changes transactions and routing.

**Reducing load on the primary** — transactional reads stay with writes when required. Ask which product reads can tolerate stale state.

**Query optimization** — expensive joins can consume shared CPU. Replicas do not make inefficient SQL free; replay and query execution compete for resources.

**Single point of failure mitigation** — a hot standby supports writer failover; critical reads can continue independently. Read availability is not the same as write availability. Recovery point objective (RPO) describes acceptable data loss; recovery time objective (RTO) describes acceptable downtime. Neither is specified numerically for this topology.

**Workload isolation** — separate priority tiers reduce interference. Reserve capacity for essential reads and avoid redirecting all failed traffic to one surviving node.

**Connection pooling** — PgBouncer and regional placement reduce connection costs. A pool limits concurrent work but cannot make a lagging replica current.

**Caching** — per-key coordination suppresses redundant fetches. A cache miss storm can consume replica resources; cache freshness and replica freshness are separate concerns.

**Scaling read replicas** — nearly 50 readers receive WAL directly from the primary. OpenAI and Azure were testing cascading replication to potentially exceed 100 replicas; the article does not report production rollout. Primary fan-out consumes CPU and network. The model in section 4 explains why relays help, and why failover becomes more complex.

**Rate limit** — limiting demand across layers protects finite capacity. A retry after a stale-read rejection should be bounded; otherwise a correctness mechanism becomes a load amplifier.

**Schema Management** — constrained changes and throttled backfills protect production. A backfill also generates WAL; estimate replication capacity before scheduling it.

**Results and the road ahead** — the January report describes millions of queries per second, near-zero replication lag, low double-digit millisecond client p99 and five-nines availability. These are reported historical results, not today's measurements or guarantees for each replica. Further write migration and cascading replication remained ongoing. The article does not disclose relay counts, per-link throughput, exact failover algorithms or consistency policies.

Reading checkpoint: explain why adding readers eventually burdens the writer, and why cascading replication is not sharding. Use the article's navigation to revisit each heading.

## 6. Exercises
1. A writer generates 12 MB/s of WAL. Estimate direct payload to 30 replicas and to three relays.
2. A replica receives WAL promptly but replays slowly. Which stage is behind?
3. A user changes a permission and immediately reads it. Is a random asynchronous replica sufficient?
4. A relay fails. What happens to downstream freshness and how should routing respond?
5. Explain why adding a replica does not increase the single writer's write capacity.

## 7. Answers
1. 360 MB/s versus 36 MB/s, excluding overhead. Downstream links still carry the remaining copies.
2. Replay/apply is behind; compare received, flushed and replayed positions and inspect resource contention.
3. No. Use an authoritative read or a verified consistency barrier; security-sensitive authorization should fail safely.
4. Descendants can stop advancing. Remove them from freshness-sensitive routing, recover or reparent safely and avoid overwhelming survivors.
5. Every write still goes through the same primary; extra readers can even add WAL shipping cost.

## 8. Interview questions
**How do you scale reads?** Start with query efficiency, cache suitable data, route eligible reads to replicas, monitor lag and reserve failure headroom. Explain consistency requirements before routing.

**Why use cascading replication?** Reduce primary fan-out by delegating shipping. Trade primary bandwidth for relay capacity, additional dependencies and more complicated failover.

**How do you provide read-your-writes?** Keep the relevant read on the authoritative writer or wait for a verified replay barrier on the chosen replica. Bound waiting and define fallback. Do not promise zero lag.

## References
- [OpenAI original case study](https://openai.com/index/scaling-postgresql/)
- [PostgreSQL warm standby and streaming replication](https://www.postgresql.org/docs/current/warm-standby.html)
- [PostgreSQL WAL introduction](https://www.postgresql.org/docs/current/wal-intro.html)
- [PostgreSQL monitoring](https://www.postgresql.org/docs/current/monitoring-stats.html)

Next: replica failover, fencing and recovery timelines.

## Downloadable study and Tech with Krishna materials

- [Study PDF](Day_022_OpenAI_PostgreSQL_WAL_and_cascading_replication.pdf)
- [Instagram draft and production notes](instagram/README.md)
- [Editable carousel](instagram/Instagram_Carousel.pptx)
- [Nine 1080×1350 PNG slides](instagram/Instagram_Carousel.zip)
- [Draft PDF](instagram/Instagram_Drafts_Day_022.pdf)
- [Reel](instagram/reel-script.md) · [Stories](instagram/stories.md)

New visual materials created as a catch-up on 2026-12-21. Fictional Arjun–Krishna teaching scenarios, not real company incidents. Drafts for review, not for automatic social publication.
