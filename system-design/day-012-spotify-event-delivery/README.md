# Day 012 — Original study guide

> Archived from the original lesson attachment (10 pages). Prose, examples and exercises are transcribed from that attachment; formatting and page-based navigation are adapted to Markdown. Diagrams are cropped directly from the original pages, not regenerated. [Primary engineering article](https://engineering.atspotify.com/2019/11/spotifys-event-delivery-life-in-the-cloud).

<!-- Original page 1 -->

## Day 012 | Spotify event delivery

SYSTEM DESIGN STUDY GUIDE • 10 December 2026 • 60–70 minutes including reading and exercises

How can a music service deliver reliable usage data when a noisy event stream, a failed worker or a growing organization threatens the pipeline? Today we move from Netflix graph processing to the operational design of a shared data platform.

### Primary reading [1]

Spotify’s Event Delivery – Life in the Cloud Bartosz Janota and Robert Stephenson · November 12, 2019. Historical production case, not a description of the current platform. ([link](https://engineering.atspotify.com/2019/11/spotifys-event-delivery-life-in-the-cloud))

### Contents and study plan

2 Events, delivery and acknowledgements (8 min)

3 Isolation, queues and capacity (8 min)

4 Migration and production scale (8 min)

5 Principles: isolation and liveness (8 min)

6 Principles: operations and managed services (8 min)

7 Principles: experiments, self-service and privacy (8 min)

8 Lessons learned and future direction (5 min)

9 Practical exercises and interview questions (10 min)

10 Answers and references (7 min)

Reading method: read the named source section before each analysis page. [1] identifies source facts; all diagrams, calculations and failure traces are teaching models unless explicitly stated otherwise.



<!-- Original page 2 -->

## 1 | Events and reliable delivery

A music player can emit a record when a song finishes. A record is not the audio itself: it is a description of an occurrence. A hypothetical record contains event_id, track_id, account_id, occurred_at and schema_version. A royalty calculation and a recommendation pipeline may use the same record for very different purposes.

![Original page 2, figure 1](diagrams/figure-01.png)

**Figure text:** Client or service · Event ingestion API · Durable message broker · Consumer / transformation · Analytical storage

A producer sends a message to a broker, which holds it until a consumer can process it. An acknowledgement is a statement about a completed step. A producer acknowledgement should mean that the agreed durability boundary has been reached, not necessarily that a report is ready. A consumer acknowledgement should follow a durable effect if losing the effect would be unacceptable.

### Failure trace: the ambiguous acknowledgement

A consumer writes event E7 to storage, then crashes before acknowledging it. The broker may deliver E7 again. If the consumer blindly increments a counter, one play becomes two. A unique event identifier and an atomic insert-or-ignore operation can prevent this particular error. This is the same principle as Stripe idempotency. It is not a claim about Spotify’s exact deduplication implementation.

At-most-once delivery risks loss; at-least-once delivery permits duplicates. Exactly-once business effects require coordination with the destination, not merely a broker setting. A retention deadline also limits how long a broker can protect an unavailable consumer.



<!-- Original page 3 -->

## 2 | Isolation, queues and capacity

A topic is a named channel. A subscription is a consumer’s independent delivery relationship with a topic. Separating streams can prevent a burst of low-value telemetry from occupying the same processing queue as royalty records. It does not automatically isolate shared network links, quotas or databases.

![Original page 3, figure 2](diagrams/figure-02.png)

**Figure text:** Shared ingestion · Royalty topic Debug topic · Royalty workers Debug workers · Royalty dataset Debug dataset

### Worked example: backlog and recovery

Assume a debug stream receives 12,000 records/s but processes 8,000/s for 15 minutes. Backlog = (12,000 - 8,000) × 900 = 3.6 million records. If capacity rises to 18,000/s while arrivals remain 12,000/s, recovery takes 3,600,000 / 6,000 = 600 seconds. Dividing by total capacity would underestimate recovery time because new work keeps arriving.

At 400 bytes per record, the backlog occupies 1.44 GB of logical payload, before metadata, replication and compression. Monitor oldest unprocessed event age as well as record count: the same count may represent very different delays for different event types.

### Service objectives

An SLI is a measured indicator, such as the fraction of hourly datasets published on time. An SLO is its target. An SLA is an agreement with consequences or commitments. A priority label is useful only if resource allocation and alerting actually reflect it. A low-priority stream still needs enough capacity to avoid indefinite starvation.



<!-- Original page 4 -->

## 3 | Current Event Delivery System

Read [1]: Current Event Delivery System. Spotify reports that compatible interfaces enabled parallel validation during its cloud migration. The old Kafka system was retired in February 2017. By early 2019, peak throughput exceeded 8 million events/s and raw daily volume exceeded 350 TB. [1]

![Original page 4, figure 3](diagrams/figure-03.png)

**Figure text:** Existing producers · Old Kafka path New Pub/Sub path · Old output New output · Compare completeness before cutover

The diagram is a migration model, not the complete historical topology. A compatibility layer keeps callers from having to change simultaneously. A shadow pipeline allows comparison of results without immediately making the new path authoritative. For a royalty dataset, compare stable event IDs and totals per time bucket, not just row counts: two datasets can have equal counts while containing different events.

A one-day full-traffic cutover is not a general recommendation. The safety comes from evidence gathered beforehand, rollback readiness and known dependencies. In an interview, propose gradual traffic movement unless the constraints justify a different strategy.

### Capacity interpretation

350 TB/day divided by 86,400 seconds is approximately 4.05 GB/s of average raw payload. Do not divide this average byte rate by the reported peak event rate to infer typical record size: the measurements describe different time aggregates. Peak throughput determines short-term provisioning; daily volume drives retention and storage cost.

Checkpoint: explain why validating identical interfaces is different from validating identical data. What would you compare if records can arrive out of order?



<!-- Original page 5 -->

## 4 | Principles, strategies, and great decisions

### Isolation per Event Type

Spotify assigned each event type its own topic, ETL and destination; priority-dependent objectives ranged from hours to 72 hours. [1] The important design boundary is the workload, not merely the machine. A team can increase capacity for one type without necessarily increasing it for every other type.

Consider two streams sharing a 10,000/s worker pool. Debug arrivals spike to 20,000/s while royalties arrive at 1,000/s. A FIFO queue makes both wait. Reserve 2,000/s for royalties and 8,000/s for debug: royalties can remain current while debug accumulates. Unused reservations may be lent to other work, provided they can be reclaimed quickly. This is an illustrative scheduling policy.

### Liveness over Lateness

Independent immutable hourly partitions let healthy streams finish while another is delayed. [1] Liveness means the system continues making progress. Completeness means the expected records are present. They are not the same property.

![Original page 5, figure 4](diagrams/figure-04.png)

**Figure text:** Hour 13: royalty READY Hour 13: debug OPEN · Hour 14: royalty READY Hour 14: debug OPEN

A consumer needing only royalty data can proceed. A report joining both types must instead wait, mark itself provisional or define a correction mechanism. Closing a partition creates a contract with downstream readers. Late data cannot simply be inserted silently if consumers assume the partition never changes. Possible general designs include correction datasets, versioned partitions and explicit reprocessing; the article does not specify every late-data mechanism.

Checkpoint: why is a global completion barrier unnecessarily restrictive for independent datasets? When would such a barrier still be necessary?



<!-- Original page 6 -->

## 5 | Principles: operating the platform

### Separation of concerns and autoscaling

The historical deployment used roughly 15 services and 2,500 virtual machines; fleet updates could take three hours. [1] Independent components are easier to scale and diagnose, but every additional deployment creates operational work. Autoscaling changes the fleet while releases are in progress, so deployment systems must reconcile desired versions with changing membership.

Illustrative autoscaling policy: estimate arrival rate and per-worker service rate, then provision workers for 70% utilization. At 50,000/s and 1,000/s per worker, ceil(50,000/700) = 72 workers. Add a backlog-age trigger and a cooldown to reduce oscillation. This estimate assumes evenly distributed work and no shared bottleneck. If a destination is saturated, adding workers can worsen overload.

### Managed services

The source identifies Pub/Sub, Cloud Storage, Compute Engine, Cloud SQL, Dataproc, Dataflow and BigQuery in its architecture. [1] Their respective roles include messaging, object storage, virtual compute, relational metadata, distributed processing, encryption processing and analytics. A managed service transfers some infrastructure responsibility, not responsibility for application correctness.

![Original page 6, figure 5](diagrams/figure-05.png)

**Figure text:** Pub/Sub · ETL compute Metadata database · Object storage / analytics warehouse

In an outage, distinguish a broker quota problem from a consumer CPU problem and a storage write problem. Observe publish errors, oldest message age, processing rate, retry rate and destination latency. Correlating these signals prevents a reflexive and potentially harmful scale-up.

Checkpoint: what does a managed queue remove from your operational workload, and what obligations remain yours?



<!-- Original page 7 -->

## 6 | Principles: experiments and governance

### Test new ideas, fail fast, and recover even faster

Spotify describes an unsuccessful Dataflow ETL attempt, custom Pub/Sub clients and a VM replacement identity conflict with Puppet. [1] These are different failure classes: a proof of concept failing production requirements, a library failing workload needs, and two lifecycle systems disagreeing about identity.

In the identity case, imagine a replacement VM inheriting the old name but not its credentials. A provisioning authority still associates the name with the old machine. The replacement fails registration, so the apparent repair does not restore service. A robust general solution uses unique instance identities or explicit credential revocation and re-enrollment. The article reports a custom health checker, not this specific proposed implementation.

### Event Delivery as a Service

A central composer provisioned resources from event definitions; a declarative successor was an ambition. [1] This is a control-plane pattern: users specify what they want, and a controller creates the necessary resources. The data plane moves the actual records. A controller should be idempotent so repeated reconciliation does not create duplicate resources.

Illustrative schema evolution: add an optional country field with a default to a record. Older data can be read by a compatible new reader. Renaming or changing a required field without a migration may break consumers. Avro compatibility depends on the actual reader/writer schemas, not just the existence of a schema registry.

### Privacy by design

Spotify used semantic schema annotations to drive encryption, access and retention policies. [1] A general design should minimize collection, restrict decryption permissions, audit access and enforce deletion across derived datasets. Encryption alone does not establish legal compliance or remove all privacy risks.



<!-- Original page 8 -->

## 7 | Lessons learned and What’s Next?

### Growth and scale

The article reports growth from 100 billion daily events in April 2017 to 500 billion in early 2019. [1] Data growth can exceed user growth because teams add instrumentation and new features. A capacity model therefore needs events per user, event size, peak-to-average ratio, retention and organizational adoption, not only user counts.

### Big systems cost big money

The source describes cost waste emerging when collection costs were hidden from producers. [1] A platform can preserve self-service while exposing estimated cost per dataset. Consider a stream of 20,000/s at 1 KB: 1.728 TB/day, or 51.84 TB over 30 days before compression. At an illustrative $0.02/GB-month, a steady 30-day retained payload costs about $1,037/month for storage alone. Compute, network, requests and redundancy are extra.

### What’s Next?

The article closes with a next-generation rollout beginning, not a completed replacement. [1] Do not assume that the 2019 architecture remains deployed unchanged. The next reading can examine the later platform and compare which constraints changed.

### Connection to dbt

Event delivery makes raw records available. dbt can then define SQL transformations in an analytical warehouse, such as daily plays by artist. It does not replace the durable broker, producer acknowledgement protocol or low-latency stream processor. A dbt model can test unique event IDs, but a failing test is not itself a mechanism for recovering lost messages.

Reading checklist: introduction; Current Event Delivery System; Principles (all seven subsections on pages 5–7); Lessons learned (both subsections); What’s Next? Use these exact headings in the linked original; individual anchors were not verified.



<!-- Original page 9 -->

## 8 | Practice before looking at answers

### Practical lab: deduplicate an event stream

Run the following Python 3 code locally. It models a consumer retry using SQLite. No cloud account is required. The primary key identifies the business event, and the database transaction makes the insert durable for a file-backed database. The in-memory version below is only a demonstration.

```
import sqlite3
```

```
db = sqlite3.connect(":memory:")
```

```
db.execute("CREATE TABLE plays (id TEXT PRIMARY KEY, artist TEXT)")
```

```
for event in [("e1", "A"), ("e1", "A"), ("e2", "A"), ("e3", "B")]:
```

```
    with db:
```

```
        db.execute("INSERT OR IGNORE INTO plays VALUES (?, ?)", event)
```

```
print(db.execute("SELECT artist, count(*) FROM plays "
```

```
                 "GROUP BY artist ORDER BY artist").fetchall())
Modify the program to store a timestamp. Then decide how to detect a repeated ID with a different
artist rather than silently ignoring conflicting payloads.
```

### Knowledge checks

1. A stream receives 30,000/s and processes 25,000/s for 10 minutes. Calculate backlog. If capacity rises to 40,000/s, how long does recovery take?

2. At 200 bytes per record and 100,000/s, calculate one day of raw data. What assumptions make this only an estimate?

3. A royalty dataset is ready but debug data is late. Should both be blocked? What if a report needs both?

### Interview questions

A. Design a migration from one broker to another without losing events. B. Explain why per-topic isolation may fail to protect a critical stream. C. Explain how to design an event provisioning controller that tolerates crashes.



<!-- Original page 10 -->

## 9 | Solutions and further reading

Lab: [('A', 2), ('B', 1)]. For conflicting payloads, compare the existing record with the incoming one and flag mismatches. A real system needs persistent storage, atomic business effects and an acknowledgement after commit. In-memory SQLite cannot survive a process restart.

1. 5,000 × 600 = 3 million records. Net recovery capacity is 10,000/s, so recovery takes 300 seconds. 2. 20 MB/s × 86,400 = 1.728 TB/day in decimal units. This excludes overhead, compression and replicas. 3. Independent consumers can proceed; a cross-stream report needs an explicit completeness or provisional-result policy.

A. Preserve interfaces, dual-run or mirror safely, compare event identities and time buckets, measure lag and errors, then cut over with a rollback plan. Avoid treating two independently acknowledged writes as an atomic operation. A durable outbox or replayable source can help recover partial delivery.

B. Separate topics can still share broker quotas, worker pools, network links and storage. Apply quotas, reserved capacity, bounded concurrency and per-stream SLOs at the actual bottlenecks. Test a noisy-neighbor failure rather than assuming isolation works.

C. Store desired configuration durably, give resources stable identities, reconcile actual state with desired state, retry idempotently and record status. Handle partial creation and deletion explicitly. A crash after creating a topic but before recording success should lead to discovery and reuse, not another topic.

### References

[1] Janota, B. and Stephenson, R. (2019-11-12). Spotify’s Event Delivery – Life in the Cloud. Primary source; historical facts throughout. ([link](https://engineering.atspotify.com/2019/11/spotifys-event-delivery-life-in-the-cloud))

Optional fundamentals: Google Cloud Pub/Sub overview; Apache Avro documentation; Google SRE Workbook: Data Processing Pipelines. These are suggested readings, not additional verified production claims. ([link](https://cloud.google.com/pubsub/docs/overview)) ([link](https://avro.apache.org/docs/)) ([link](https://sre.google/workbook/data-processing/))

Revision takeaway: isolate workloads by their operational needs, define the durability boundary, and make the cost and correctness of delivery observable.


