# Day 010 — Original study guide

> Archived from the original lesson attachment (10 pages). Prose, examples and exercises are transcribed from that attachment; formatting and page-based navigation are adapted to Markdown. Diagrams are cropped directly from the original pages, not regenerated. [Primary engineering article](https://netflixtechblog.medium.com/how-and-why-netflix-built-a-real-time-distributed-graph-part-2-building-a-scalable-storage-layer-ff4a8dbd3d1f).

<!-- Original page 1 -->

## Day 010 | Netflix Distributed graph storage

SYSTEM DESIGN STUDY GUIDE • 8 December 2026 • 60–70 minutes

Central question: how can a graph with billions of entities be stored without requiring a specialized graph database? Today continues Day 009, which covered event ingestion and Flink transformations.

### Primary reading [1]

Luis Medina and Ajit Koti, 14 November 2025. How and Why Netflix Built a Real-Time Distributed Graph: Part 2 — Building a Scalable Storage Layer. Read the article alongside pages 5–8. Source facts are marked [1]; other examples are teaching models, not Netflix implementation specifications. ([link](https://netflixtechblog.medium.com/how-and-why-netflix-built-a-real-time-distributed-graph-part-2-building-a-scalable-storage-layer-ff4a8dbd3d1f))

### Contents and suggested study time

2 | Graphs, keys and adjacency lists — 8 min

3 | Cassandra, partitioning and consistency — 10 min

4 | Updates, expiry and capacity — 8 min

5 | Article: Introduction, The Graph Data Model, Graph Databases — 8 min

6 | Article: Why KVDAL? — 8 min

7 | Article: Namespaces — 6 min

8 | Article: By the numbers; Looking Ahead — 5 min

9 | Practical lab and exercises — 10 min

10 | Answers and interview preparation — 7 min



<!-- Original page 2 -->

## 1. Graphs and direct lookups

A graph is a collection of nodes (entities) and edges (relationships). A property graph also attaches attributes to each entity or relationship. A member, a device and a movie can be nodes; a viewing relationship can have a timestamp. The graph is a logical data model, not necessarily a particular database product.

![Original page 2, figure 1](diagrams/figure-01.png)

**Figure text:** Account A WATCHED edge Movie M

Suppose a relational edge table contains source, destination, relationship type and timestamp. To find movies watched by A, a database can use an index on (source, type) rather than scan every row. A graph-oriented storage layout can instead group all outgoing edges of a given type under A. Both approaches can be efficient; the important question is what access pattern the storage engine supports.

### Key-value storage and adjacency

A key-value store retrieves a value using an identifier. A map of maps adds a second key: first locate a group, then retrieve a particular member of the group. An adjacency list is the collection of neighbors of a node. It naturally fits this structure.

```
nodes[A] = {plan: "standard"}
watched[A][M1] = {last_seen: 100}
watched[A][M2] = {last_seen: 120}
watched[B][M1] = {last_seen: 130}
```

A lookup of watched[A] returns M1 and M2; watched[A][M2] returns one relationship. To find everyone who watched M1, however, this layout is not enough for a cheap direct lookup. A reverse index keyed by movie would help, at the cost of additional writes and consistency management. That reverse index is an illustrative design, not a claim about Netflix.

### Checkpoint

Explain why retrieving all neighbors of A is different from searching all edges for a timestamp. A local adjacency lookup does not automatically provide a global property index.



<!-- Original page 3 -->

## 2. Distributed storage foundations

A single machine has finite disk, memory, CPU and network capacity. Partitioning distributes different keys across machines; replication stores copies of the same data for resilience. These are separate decisions. Apache Cassandra is a distributed wide-column database that uses partition keys to place records and clustering keys to organize rows within a partition.

![Original page 3, figure 2](diagrams/figure-02.png)

**Figure text:** Client Coordinator Partition replicas

In a simplified Cassandra model, a hash of the partition key determines the replica set. A coordinator forwards the operation and waits for the acknowledgements required by the selected consistency level. A partition key that distributes ordinary accounts evenly may still concentrate traffic for an unusually popular account. This is called a hot partition. Adding machines does not automatically split a single hot key.

### Writes, reads and consistency

Cassandra commonly records writes in a commit log and memory structure, then flushes sorted immutable files to disk. Compaction merges files and removes obsolete data when safe. Reads may consult multiple structures. These details explain why a write-friendly engine still needs disk headroom and background maintenance.

With three replicas, an illustrative quorum is two. A read quorum and write quorum overlap, but overlap alone is not a complete guarantee of linearizability under all concurrent operations. A weaker read policy may return an older value. Choose consistency based on the consequence of stale data, not only speed. The Netflix article does not disclose its exact replication factor or consistency settings.

### Failure trace (illustrative)

If one of three replicas is unavailable, a two-acknowledgement write may still succeed. If two are unavailable, that write cannot meet its policy. A client timeout leaves the outcome uncertain; retrying a stable key can avoid duplicate relationship identities, but it does not by itself prevent stale updates from winning.

Optional pre-reading: Apache Cassandra documentation. ([link](https://cassandra.apache.org/doc/latest/))



<!-- Original page 4 -->

## 3. Lifecycle, skew and capacity

### Upserts and time to live

An upsert inserts a missing key or updates an existing key. If the graph represents the most recent viewing relationship, overwriting the same edge is useful. If the requirement is to preserve every viewing session, overwriting loses history. Keep event history separately or give each session a distinct identity. A time to live (TTL) expires data after a configured period. Expiry is logical; reclaiming physical disk may require later maintenance.

Consider an event at time 120 followed by a delayed event at time 100. Blindly overwriting the edge with 100 makes the latest timestamp wrong. A design can compare event times, use versioning or enforce ordering. These are possible safeguards, not documented Netflix mechanisms.

### Worked example: storage and amplification

Assume 100 million edges, each with a 200-byte encoded value. Logical payload is 20 GB (decimal). Three replicas imply 60 GB of payload before keys, metadata, compaction headroom and compression. If a reverse index stores an equally sized copy, the illustrative total doubles to 120 GB. This is not a Netflix capacity estimate.

### Worked example: fan-out

A node with 50 neighbors, each with 40 neighbors, produces up to 2,000 second-hop candidates before deduplication. If every candidate is 200 bytes, the payload alone is 400 KB. With 100 such queries per second, that is 40 MB/s. Limit depth, filter early, paginate and cap concurrency to avoid overwhelming storage. Exact graph traversal implementation belongs to Part 3.

### Connection to dbt and Day 009

Kafka carries events, Flink computes graph updates, and the online store serves low-latency lookups. dbt typically transforms data already loaded into an analytical platform; it could support offline reporting or validation but is not a substitute for this online storage layer. This is a conceptual comparison, not a claim that Netflix uses dbt here.



<!-- Original page 5 -->

## 4. Reading the article: the problem

Open primary article [1] and read the first three headings in order. The following is a reading companion; the article remains the source of record. ([link](https://netflixtechblog.medium.com/how-and-why-netflix-built-a-real-time-distributed-graph-part-2-building-a-scalable-storage-layer-ff4a8dbd3d1f))

### Introduction / The Graph Data Model

Netflix moves from generating graph primitives to storing them. Its property graph contains typed entities and relationships with identifiers and metadata. [1]

Reasoning: distinguish the write path (events become durable relationships) from the read path (a caller retrieves relationships). The storage design must support both without requiring a scan across the entire graph. Ask yourself which fields determine identity and which fields change over time.

### Graph Databases

Netflix evaluated Neo4j and AWS Neptune. Its evaluation identified scale, ingestion, query and internal operational-support concerns; it did not adopt either for this workload. [1]

The subsections Scale and performance limitations, Workload complexity, and Internal support are important because they show three different decision criteria. A database may have an expressive query language yet fail a throughput target, or meet a benchmark yet be expensive for a team to operate. A single writer can become a bottleneck when incoming writes exceed its sustainable capacity. A graph engine with a large working set can face memory pressure. Neither observation establishes that all versions or deployments of these products have the same limitations.

### Alternatives and decision

An alternative is to store graph relationships in an existing distributed database and implement graph traversal above it. This sacrifices some native graph features but can reuse established operational tooling. Compare the total cost: query expressiveness, workload performance, maintenance expertise and migration risk. The article reports evaluations, not a production migration from Neo4j or Neptune.

Reading checkpoint: identify the difference between a logical graph model and a native graph database. Which criterion would matter most if your company already operated Cassandra reliably?



<!-- Original page 6 -->

## 5. Reading the article: Why KVDAL?

Return to [1], heading Why KVDAL? ([link](https://netflixtechblog.medium.com/how-and-why-netflix-built-a-real-time-distributed-graph-part-2-building-a-scalable-storage-layer-ff4a8dbd3d1f))

Netflix selected its Cassandra-backed Key-Value Data Abstraction Layer (KVDAL). A record identifier selects a sorted collection of keyed items. Nodes occupy one item; outgoing relationships use the source identifier and destination items. Repeated identities are overwritten; expiry is configurable at multiple levels. [1]

### The KVDAL Data Model / Mapping Graphs to Key-Value Storage

![Original page 6, figure 3](diagrams/figure-03.png)

**Figure text:** record ID: A Sorted item keys Values / properties

```
Illustrative namespace: account_watched_title
record A:
    M1 -> {last_seen: 100}
    M2 -> {last_seen: 120}
record B:
    M1 -> {last_seen: 130}
```

The first key locates the neighborhood; the second key selects an individual relationship. A sorted collection can support efficient key-range retrieval, depending on the API and key encoding. Do not assume arbitrary property predicates are indexed. For example, a timestamp stored only in a value may require reading candidate items before filtering.

### Data Lifecycle

Trace a new viewing event: the processing job produces a node update and edge update; the storage interface locates the record and writes the item. A second viewing of the same relationship updates its properties. If a new movie is watched, a new item appears in the existing neighborhood. Expiry limits the lifetime of retained graph data. The exact write ordering, conflict resolution and cross-record atomicity are not specified.

Failure scenario: if a node write succeeds but its related edge write fails, a reader might see incomplete graph data until recovery. A durable replay mechanism and idempotent writes can help, but the article does not establish a cross-record transaction or a particular repair protocol. This is a design question to carry into Part 3.



<!-- Original page 7 -->

## 6. Reading the article: Namespaces

Return to [1], Namespaces: The key to flexibility and scale ([link](https://netflixtechblog.medium.com/how-and-why-netflix-built-a-real-time-distributed-graph-part-2-building-a-scalable-storage-layer-ff4a8dbd3d1f))

Netflix assigns a namespace to each node or edge type. Namespaces can share infrastructure or use separate backends, allowing independent tuning and isolation. New graph types can be added through new namespaces and processing changes. [1]

### Before and after: conceptual deployment options

![Original page 7, figure 4](diagrams/figure-04.png)

**Figure text:** Accounts Shared cluster Viewing + devices

![Original page 7, figure 5](diagrams/figure-05.png)

**Figure text:** Viewing traffic Dedicated cluster Independent tuning

These are deployment options, not a chronological account of a specific migration. A namespace is a logical boundary; physical isolation only follows if resources are actually separated. A shared cluster may still experience contention across namespaces. Dedicated clusters can reduce that contention, but increase operational overhead and may leave capacity unused during quiet periods.

### One namespace per node and edge type

Imagine viewing edges require 80% of writes while device edges receive 5%. Scaling every type together would waste resources. Separate placement lets the busiest type receive more capacity while quieter types remain shared. Cache policies can also differ by workload. However, splitting by type does not solve a hot key inside a type, and multi-type traversals may cross several storage systems.

### Flexibility when adding new entity types

For a hypothetical live-event feature, define the identity and retention of event nodes and participation edges, provision storage, update producers and processors, then validate with a small rollout. Plan backfills, schema compatibility and query behavior when old and new data coexist. These are recommended engineering checks, not a disclosed Netflix rollout procedure.

Checkpoint: why is a namespace not the same thing as a physical shard? Explain when moving a namespace to a dedicated cluster would help and when it would not.



<!-- Original page 8 -->

## 7. Reading the article: results and future

Return to [1], By the numbers and Looking Ahead ([link](https://netflixtechblog.medium.com/how-and-why-netflix-built-a-real-time-distributed-graph-part-2-building-a-scalable-storage-layer-ff4a8dbd3d1f))

At publication, Netflix reported over 8 billion nodes, 150 billion edges, approximately 2 million reads/s and 6 million writes/s, 27 namespaces, 12 Cassandra clusters and 2,400 EC2 instances. It described single-digit millisecond access latency and plans for a generalized graph abstraction. [1]

### Interpreting the numbers

The figures describe aggregate workload and deployment scale, not a benchmark of one machine. Dividing 6 million writes/s by 2,400 instances gives 2,500 writes/s per instance as a purely arithmetic average. It is not measured per-instance throughput: replication, skew, hardware differences and background work invalidate that interpretation. Likewise, single-digit millisecond access is not a promise that a multi-hop graph query completes in that time.

The authors describe iterative data-model changes and scaling challenges, but do not provide a detailed incident timeline, exact partition sizes, replication factors, latency percentiles or cost breakdown. Do not invent them. Their scalability claim should be read in the context of adding resources across independent workloads, not as a guarantee that any arbitrary graph query scales linearly.

### End-to-end recap

![Original page 8, figure 6](diagrams/figure-06.png)

**Figure text:** Kafka Flink Data Mesh KVDAL

Day 009 explained why the stream pipeline is split by input type. Today explains why the persistent graph is split by entity and relationship type. Both designs use workload isolation: separate things that need different scaling and operational policies. The next article addresses the query layer, where fan-out, filtering and network latency become central.

The broader abstraction was described as future work in this article; this lesson does not assess its subsequent deployment status.



<!-- Original page 9 -->

## 8. Lab and knowledge checks

Run this small Python 3 example locally. It models a two-level map, not Cassandra. It deliberately uses a maximum timestamp to handle late events in this toy setting.

```
edges = {}
```

```
def update(src, dst, ts):
    items = edges.setdefault(src, {})
    items[dst] = max(items.get(dst, ts), ts)
```

```
for event in [("A", "M1", 100), ("A", "M2", 120),
              ("A", "M1", 130), ("A", "M1", 90)]:
    update(*event)
print(edges["A"])
print([m for m,t in edges["A"].items() if t >= 120])
```

Predict the output before running. Then add a second account and implement a reverse lookup. First scan every account; next maintain a reverse dictionary on each update. Compare the work done during reads and writes.

### Exercises (answers on next page)

1. A graph has 500 million edges at 160 bytes each. Estimate logical payload and three-copy payload. What costs are missing?

2. One account has 10,000 neighbors; each has 100 neighbors. Estimate the maximum second-hop candidates. Suggest two controls.

3. A relationship expires after 30 days. An old event arrives on day 29. Should it extend expiry? Explain two possible business semantics.

4. A namespace is moved to a dedicated cluster, but one key still receives 40% of requests. Explain why the migration may not solve the bottleneck.

5. Sketch a failure where a replay overwrites newer graph state. Explain how stable identity and event ordering address different problems.



<!-- Original page 10 -->

## 9. Answers and interview practice

Lab: {'M1': 130, 'M2': 120}; the filtered list contains M1 and M2. A reverse dictionary improves lookup by movie but requires maintenance on every relationship update or deletion.

1. 80 GB logical; 240 GB with three copies. Missing costs include keys, metadata, indexes, compression, temporary compaction space and operational headroom.

2. Up to 1 million candidates before deduplication. Limit depth and per-hop edge count; also filter early and cap concurrency.

3. If retention measures event age, use the event timestamp and do not extend the life of stale activity. If retention measures time since ingestion, extending may be intended. Choose explicitly and handle clock skew.

4. Physical isolation protects other workloads, but a single partition can still saturate its replica set. Consider a bucketed key layout, caching, or workload-specific limits; bucketing complicates reads.

5. A newer event at time 130 is stored; replay of time 90 overwrites it. Stable keys prevent duplicate identities, while version checks or ordered processing prevent stale state regression.

### Three interview questions

Why store a graph in a key-value database? When dominant queries are neighborhood lookups, adjacency lists provide a direct access path and reuse a scalable storage platform. The trade-off is implementing richer traversal and indexing above storage.

How would you handle a supernode? Measure partition size and access skew, then consider pagination, caching, bucketing and bounded fan-out. Bucketing spreads load but adds coordination and read amplification.

How do you keep a derived graph correct? Define identity, update ordering, retention and replay behavior. Use durable inputs, idempotent updates where appropriate, reconciliation and freshness monitoring. Do not promise exactly-once semantics without an end-to-end protocol.

### References

[1] Netflix TechBlog, Part 2 (14 Nov 2025). Section names on pages 5–8 are reading locators; direct section anchors were not verified. Cassandra documentation is optional background. ([link](https://netflixtechblog.medium.com/how-and-why-netflix-built-a-real-time-distributed-graph-part-2-building-a-scalable-storage-layer-ff4a8dbd3d1f)) ([link](https://cassandra.apache.org/doc/latest/))


