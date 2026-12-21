# Day 023 — OpenAI PostgreSQL: Failover, fencing and recovery

21 December 2026 · Beginner to intermediate · 60–75 minutes including reading and exercises.

> Recovery edition: today's scheduled response discussed this topic but only its opening is accessible. This guide reconstructs the accessible concepts and adds newly researched explanations and examples; it is not a verbatim archive.

## Reading plan

1. Recap replication and durability (10 min).
2. Learn availability, failover, fencing and timelines (20 min).
3. Read the original article sections and work through failure scenarios (20 min).
4. Exercises and interview practice (15–25 min).

**Original case study:** [Scaling PostgreSQL to power 800 million ChatGPT users](https://openai.com/index/scaling-postgresql/), Bohan Zhang, OpenAI Engineering, January 22, 2026. Read the headings *Single point of failure mitigation* and *Scaling read replicas* in the original article. [Day 022](../day-022-openai-replication/) covers WAL and replica lag. The case-study analysis below identifies reported production facts; all example topologies, timings and workloads are fictional teaching models.

## 1. From a database write to a recoverable copy

A learning platform saves a student's course progress. A request travels from the browser to the application API, then to a PostgreSQL primary (the database authorized to write). The API runs a transaction:

```sql
UPDATE course_progress
SET completed = TRUE
WHERE student_id = 101 AND lesson_id = 23;
```

The primary records changes in write-ahead log (WAL). Under normal durable commit settings it flushes the required WAL locally before successfully acknowledging the commit. A physical standby follows this history by receiving and replaying WAL; receiving, persisting and applying it are different stages. An asynchronous follower can be temporarily behind. An index speeds up locating a row; MVCC allows transactions to see appropriate versions; neither makes a second writer authoritative. A connection pool reuses connections but needs to reconnect when the writer changes.

```mermaid
flowchart LR
  U[Student] --> A[Application]
  A -->|transaction| P[Primary: writer]
  P -->|WAL stream| S[Standby: recovery]
  S -->|eligible read| R[Read service]
```

**Checkpoint:** if the primary dies after acknowledging an asynchronous commit but before the standby receives it, can the promoted standby guarantee that commit exists? No. Local durability does not imply a remote copy has the same state.

## 2. Availability is about a function, not merely a server

A single point of failure (SPOF) is a dependency whose failure stops a required function. Ten API servers cannot save course progress if there is only one unavailable database writer. However, if independent replicas still serve eligible read requests, students may still browse course content. Design separate availability objectives for reads and writes; distinguish remaining available from having the latest state.

High availability (HA) reduces interruption by maintaining a prepared replacement. A standby can be cold (needs substantial setup or restore), warm (partially prepared), or hot (already running and maintaining state). In PostgreSQL, hot standby specifically permits read-only queries during recovery; a managed HA standby may not be exposed to application traffic.

**Failover** transfers responsibility after failure; a planned switchover is a deliberate role change for maintenance or testing. Replication is not a backup: an accidental deletion can replicate too. Use independent point-in-time recovery backups and restore tests.

```mermaid
flowchart TB
 subgraph Before
 A[API] --> P[Primary A: writer]
 P -->|WAL| S[Standby B]
 end
 subgraph After_safe_failover
 A2[API] --> S2[New primary B: writer]
 P2[Old A: fenced]
 S2 -.->|rebuild standby| C[New or repaired replica]
 end
```

## 3. Why an unreachable primary is not necessarily dead

Networks can fail independently of processes. A heartbeat timeout means a peer was not observed within a deadline; it does not prove the peer has stopped accepting traffic. Imagine an exam registration system with one seat left. Arjun's initial design promotes B immediately when A stops answering the monitor. But an isolated A still receives transactions from Student 1, while Student 2 reaches B. Both believe they own the final seat.

```mermaid
flowchart LR
 U1[Student 1] --> A[Old primary A: writes]
 U2[Student 2] --> B[Promoted B: writes]
 A -. network partition .- B
 A --> X[Seat sold to 1]
 B --> Y[Seat sold to 2]
```

This is split-brain: independent authorities accept incompatible updates for the same single-primary dataset. It is different from stale reads on a read-only replica and from two transactions contending on one database. Replicating each conflicting history later does not magically reconcile the business invariant. A monitor's inability to see a primary is not a sufficient proof that promotion is safe.

## 4. Fencing and authority

Fencing prevents an outdated writer from accepting authoritative changes. This is a distributed-systems safety property, not merely a database setting. A coordinator may establish authority with a quorum, lease or a managed platform mechanism. Depending on design, it may revoke network or storage access, stop the old instance, or require a monotonically increasing fencing token checked by the resource that accepts writes. A token only helps if stale operations are rejected at the enforcement point; a routing change alone does not stop existing connections. A lease alone is unsafe if expired holders continue writing unchecked.

A conceptual safe sequence (the exact implementation may differ):

1. Detect health failure and distinguish uncertain reachability from known failure.
2. Establish permission to transfer writer authority; if safety cannot be established, reject writes.
3. Fence the previous writer.
4. Pick an eligible standby, check durable WAL/timeline and promote it.
5. Route new transactions to the authoritative writer; drain/reconnect old sessions.
6. Confirm health and business invariants, restore replica capacity and monitor lag.

```mermaid
sequenceDiagram
 participant M as Coordinator
 participant A as Old primary
 participant B as Standby
 participant R as Router
 M->>M: Establish authority
 M->>A: Fence old writer
 M->>B: Promote eligible standby
 M->>R: Publish authoritative endpoint
 R->>B: New write transaction
 Note over A,B: Only one authoritative writer
```

The arrow to A represents enforced fencing, not a request that assumes A is reachable. In a real deployment the platform may perform fencing externally. PostgreSQL supplies promotion primitives, but its native database process is not a complete distributed failure detector or orchestration system. [PostgreSQL failover documentation](https://www.postgresql.org/docs/current/warm-standby-failover.html) explains why the previous primary must not resume its old role after failover.

## 5. Recovery objectives, worked numbers and retries

RTO (recovery time objective) is the targeted maximum duration for restoring a function. RPO (recovery point objective) is the targeted acceptable loss window, measured from the available recovery point. They are goals, not measured outcomes. Suppose a fictional example has these events:

| Relative time | Event |
|---|---|
| -2 s | Last durable change present on standby |
| -1 s | Primary acknowledges a later transaction |
| 0 s | Primary becomes unavailable |
| 4 s | Health detector signals failure |
| 7 s | Authority established and old writer fenced |
| 12 s | Standby promoted |
| 18 s | Application reconnects, validates and resumes writes |

Illustrative observed write interruption: 18 seconds. Possible acknowledged changes from the last 2 seconds are missing from the new writer; the specific later transaction may be lost if not recovered. A target RTO of 30 seconds is met; a target RPO of zero is not assured by this asynchronous design. A standby's replay lag alone is not proof of data loss: received durable WAL may be replayed before promotion. Check durable positions and timelines.

Synchronous replication can reduce acknowledged-write loss risk, depending on the standby acknowledgement mode and eligibility of the promoted node. It trades latency and availability against durability: if required synchronous acknowledgements cannot be obtained, writes may block. It cannot guarantee against every correlated failure.

A network error after a transaction is sent is ambiguous: the primary may have committed before the connection disappeared. Retrying blindly can duplicate an operation. Use a business operation key and a uniqueness constraint committed atomically with the effect. Retry transient failures using bounded attempts, exponential backoff and jitter, then return an honest status. An idempotency record lost during asynchronous failover may itself need reconciliation; do not promise exactly-once effects across external services based solely on a database constraint.

## 6. Timeline and restoring redundancy

After promotion, PostgreSQL starts a new WAL timeline; timeline history records the branch point. The old writer may have accepted changes not present in B. Do not simply restart A as a writer or attach divergent data files to B. First preserve any evidence needed to reconcile missing business operations, then reconfigure A as a standby from the authoritative timeline with suitable recovery procedures (e.g., pg_rewind where prerequisites hold, or rebuild from a fresh base backup). A failed standby need not cause writer failover. Restore HA capacity because the first failover may leave the system with no prepared replacement.

Cascading replication increases the number of dependencies: descendants of a failed relay can stop advancing. Reparent only to a valid upstream with the required WAL and timeline. If history is unavailable, rebuild. Route freshness-sensitive requests away from lagging readers; protect surviving replicas from a traffic surge.

## 7. Read the actual OpenAI article

The checkpoints follow the relevant original headings in order. Use the article's contents links. Source [1] is the production report; [2–4] are general PostgreSQL documentation.

### Single point of failure mitigation
OpenAI reports that critical read paths were routed away from the single writer, that its Azure PostgreSQL primary uses HA with a hot standby, and that geographically local replica redundancy has spare capacity. The objective is to preserve reads during writer downtime and shorten write disruption. [1]

**Engineering analysis:** before isolation, an otherwise read-only request may be coupled unnecessarily to the writer. After isolation, a read route can remain useful independently. The benefit depends on which reads can tolerate lag and whether their other dependencies remain healthy. For example, a student's course catalog can remain accessible even while saving progress is unavailable. Not all reads are safe to move: reads inside a write transaction or those enforcing recent permission changes need stronger consistency. A fallback to the writer during replica failure may overload it and cause a broader failure. Build freshness thresholds, bounded retries and headroom.

### Workload isolation
The reported separation of high- and low-priority workloads gives us a useful failure-design pattern: protect essential paths from resource-heavy queries. [1] During failover, new connections and replay may consume CPU at the same time; a priority policy is more valuable than merely increasing node count. Keep emergency capacity and test what happens when a surviving pool receives traffic from a failed replica.

### Connection pooling and Caching
PgBouncer and cache coordination are deployed techniques described in the article. [1] A pool is not an authority coordinator; stale sessions may need termination/reconnection. Cached results are not inherently current, and a burst of simultaneous cache misses during recovery can magnify load. Give clients bounded timeouts and coalesce safe duplicate fetches.

### Scaling read replicas
At publication, nearly 50 readers were fed by the primary; OpenAI and Azure were testing relayed WAL distribution for potentially more than 100 readers. [1] The additional relay layer was not reported as deployed. Day 022 modeled how relays shift fan-out cost. Today's analysis adds the safety question: if the writer or relay fails, which copies share the authoritative timeline, and which still have enough WAL to reconnect? Every relay adds a failure dependency, so test partial network loss, stale followers and reconstruction before rollout.

### Rate limit, Schema Management, Results and the road ahead
Bound demand and expensive queries during a degraded period; schema changes and backfills can increase work just when the system has less capacity. The report describes millions of QPS, near-zero lag, low double-digit millisecond client-side p99 and five-nines availability at publication. [1] These are historical reported overall results, not a measured failover time or a numeric RPO. The single-writer architecture remains an important constraint; migration and cascading replication are continuing work. Exact fencing mechanism, promotion eligibility criteria, synchronous settings, coordination algorithm, topology, incident timeline and recovery objectives are not disclosed. Do not infer them from the reported availability.

**Reading checkpoint:** sketch the deployed writer/HA standby and replicas, then separately sketch a hypothetical cascading arrangement. Label which parts are fact and which are conceptual. Explain why the article calls out operational complexity.

## 8. Practice lab

Use two local test databases or a whiteboard; do not run failover commands against production. Refer to [exercises and worked answers](exercises.md) and [interview questions](interview-questions.md).

- Design a read/write routing policy for a learning platform with stale-tolerant catalog reads but current enrollment/permission reads.
- Draw a network partition where the old primary remains reachable by some clients. Identify the enforcement point that must reject stale writers.
- Compute recovery observations from section 5, and explain why RPO is a target rather than the most recent replay delay.
- Explain why successful promotion is not the end of an incident: restore redundancy and reconcile uncertain operations.

## 9. Revision takeaway

Failover is a transfer of authority, not just spinning up another database. Replication makes copies; fencing prevents simultaneous stale authority; recovery re-establishes a coherent history and redundancy. Protect users by keeping independent safe reads available while refusing writes when authority is uncertain.

Next: failure detection, backpressure and retry storms, then production load shedding in the original article.

## Sources
[1] [OpenAI, Bohan Zhang, January 22, 2026](https://openai.com/index/scaling-postgresql/).
[2] [PostgreSQL failover](https://www.postgresql.org/docs/current/warm-standby-failover.html).
[3] [PostgreSQL warm standby](https://www.postgresql.org/docs/current/warm-standby.html).
[4] [PostgreSQL pg_rewind](https://www.postgresql.org/docs/current/app-pgrewind.html).


## Downloadable study and Tech with Krishna materials

- [Study PDF](Day_023_OpenAI_PostgreSQL_Failover_and_fencing.pdf)
- [Instagram draft and production notes](instagram/README.md)
- [Editable carousel](instagram/Instagram_Carousel.pptx)
- [Nine 1080×1350 PNG slides](instagram/Instagram_Carousel.zip)
- [Draft PDF](instagram/Instagram_Drafts_Day_023.pdf)
- [Reel](instagram/reel-script.md) · [Stories](instagram/stories.md)

New visual materials created as a catch-up on 2026-12-21. Fictional Arjun–Krishna teaching scenarios, not real company incidents. Drafts for review, not for automatic social publication.
