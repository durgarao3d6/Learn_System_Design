# Day 005 — Original study guide

> Archived from the original lesson attachment (10 pages). Prose, examples and exercises are transcribed from that attachment; formatting and page-based navigation are adapted to Markdown. Diagrams are cropped directly from the original pages, not regenerated. [Primary engineering article](https://blog.cloudflare.com/instant-purge/).

<!-- Original page 1 -->

SYSTEM DESIGN MASTERCLASS / DAY 005

## Global cache invalidation: distribution and reliability

Cloudflare | Case study, part 2 | 3 December 2026

Today we finish the technical analysis begun on Day 004. You already know why a content delivery network (CDN) caches objects and why tags help invalidate related files. Now learn how a purge travels across the network, why the old architecture stopped scaling, and how to reason about correctness when messages arrive late.

Primary reading [1]: Instant Purge: invalidating cached content in under 150ms, Alex Krivit, Tim Kornhammar and Connor Harwood, September 24, 2024. ([link](https://blog.cloudflare.com/instant-purge/))

### Contents and study plan

2 | Control plane and fan-out (8 min)

3 | Queues, throughput and storage (8 min)

4 | Delivery failures and ordering (8 min)

5 | Source analysis: early design and bottlenecks (8 min)

6 | Source analysis: coreless and local indexing (8 min)

7 | Source analysis: CacheDB and results (8 min)

8 | Worked architecture and failure scenario (6 min)

9 | Practical lab and questions (10 min)

10 | Answers, coverage and references (6 min)

Read the linked original alongside pages 5–7. All invented numbers and diagrams in this guide are teaching models, not Cloudflare telemetry. The historical article is used deliberately to complete the current case study rather than selecting a new company today.



<!-- Original page 2 -->

SYSTEM DESIGN MASTERCLASS / DAY 005

## 1. Control plane and fan-out

A data plane handles ordinary user requests: a browser asks for an image and an edge server returns it. A control plane changes how the data plane behaves: an administrator asks the CDN to invalidate an image. These two paths have different workloads and different reliability requirements. A purge is small in bytes but can affect a very large number of requests.

![Original page 2, figure 1](diagrams/figure-01.png)

**Figure text:** Browser Edge cache Origin

The diagram shows the request path on a miss; on a hit the edge returns the stored response without contacting the origin. The control path instead starts with an authenticated application programming interface (API) call. It must identify the tenant and purge scope before distributing the instruction.

![Original page 2, figure 2](diagrams/figure-02.png)

**Figure text:** Purge API Distributor Edge machines

### Hub-and-spoke versus peer distribution

In a hub-and-spoke network, each regional site sends its control message to a central hub, which distributes it to other sites. This is easy to reason about because one place handles ingress, but all traffic competes for its resources. A peer-based design allows ingress closer to the sender and distributes work across sites. Peer-based does not necessarily mean every node talks to every other node.

Imagine a local site is 100 milliseconds away from a hub in each direction. A local invalidation that must visit the hub and return incurs at least 200 milliseconds of network delay before processing. Removing that detour helps local responsiveness, though distant sites still need to receive the message.

### Fan-out

Fan-out means one operation produces multiple downstream operations. If 20 sites each have 50 machines, a purge that must reach every machine entails 1,000 deliveries. Hierarchical fan-out can move the burden of 50 local deliveries to each site rather than requiring the original sender to manage 1,000 connections. Total work still exists; its placement changes.



<!-- Original page 3 -->

SYSTEM DESIGN MASTERCLASS / DAY 005

## 2. Queues, throughput and storage

A queue holds work that has arrived but has not yet been processed. A producer adds an item; a consumer removes or acknowledges it after processing. A durable queue stores enough state to survive a process restart. Durability is a design choice, not an automatic property of every queue.

![Original page 3, figure 3](diagrams/figure-03.png)

**Figure text:** Producer Queue Consumer Storage

Suppose a consumer processes 800 messages per second and receives 1,200 per second for five seconds. The backlog grows by 400 per second, reaching 2,000 messages. If arrivals then fall to 400 per second, spare capacity is 400 per second and the backlog drains in five seconds. Queues absorb bursts, not permanent overload. A rate limiter or backpressure mechanism must eventually slow producers or reject work.

### Batching and write amplification

Batching combines several operations into one storage or network transaction. If a transaction has a fixed overhead of 2 ms, ten individual operations pay 20 ms of overhead, while one batch pays 2 ms. But waiting to fill the batch adds delay. A timer or maximum batch size bounds this waiting period.

A system that retains invalidation records for a fixed duration consumes storage proportional to the arrival rate. For example, 100 purges/s × 200 bytes × 86,400 seconds = 1.728 GB per day before indexing, replication or compression. Retaining seven days costs about 12.1 GB per copy. Doubling traffic doubles that history footprint. This is why a small message can create a large fleet-wide storage cost.

### Local embedded storage

An embedded key-value database is a library used by a process to persist values indexed by keys. Unlike a remote database server, it can avoid a network round trip for each lookup. A local service can expose this library to a nearby proxy through a Unix domain socket, a communication endpoint on the same operating system. Local storage still needs crash recovery, capacity planning and cleanup.



<!-- Original page 4 -->

SYSTEM DESIGN MASTERCLASS / DAY 005

## 3. Delivery failures and ordering

A network timeout does not prove that a message was lost. The receiver may have applied it and the acknowledgment may have been lost. Retrying is therefore necessary in many systems, but it can produce duplicates. Idempotency means repeating the same logical operation has no additional effect on the intended state.

Consider a purge with version 7. An edge stores a cached object at version 6. On receiving the purge, it marks version 6 invalid. If it receives the same purge twice, it should not accidentally invalidate a newly fetched version 8. A simple teaching design stores the highest invalidation version for each key and only serves objects newer than that version. Versions must come from a meaningful ordering mechanism; unrelated wall clocks may disagree.

### What if an edge is disconnected?

A site may be reachable by users but unable to receive control messages. If it continues serving its cache, users may see old content. A conservative design could bypass cache until the site catches up; this protects freshness but increases origin traffic. Another design may allow bounded staleness with an explicit expiry policy. Neither is free. A returning machine must reconcile missed updates before serving if strict freshness is required.

### Acknowledgments and completion

An acknowledgment can mean received, persisted, logically applied or physically deleted. These are not interchangeable. Define which event stops your latency timer. If three sites complete in 40, 80 and 300 ms, an all-site completion metric is 300 ms, not the average of the three. A slow or unreachable site dominates the result.

These are general engineering models. The primary article does not specify its exact acknowledgment protocol, durable queue guarantees, ordering scheme or disconnected-site recovery policy. Do not attribute the illustrative version algorithm to Cloudflare.



<!-- Original page 5 -->

SYSTEM DESIGN MASTERCLASS / DAY 005

## 4. Original article: the old architecture

Reading checkpoint: Open the original article and locate Why cache and purge?; One-to-many purges on Cloudflare; Just in time. Section links are to the article itself; heading anchors were not verified. ([link](https://blog.cloudflare.com/instant-purge/))

Source facts [1]: URL purges derive a storage key from request attributes; flexible purges target response metadata or broader scopes. The old system compared insertion and purge timestamps at read time.

Analysis: a request key can be computed without inspecting stored objects. A response tag cannot generally be inferred from the URL. This is why a tag purge requires either an index or a predicate evaluated when a file is read. Lazy invalidation chooses the second option. It avoids a costly immediate scan but creates a dependency on historical invalidation records. If you delete those records too early, a previously invalidated file may appear valid again.

Reading checkpoint: Open the original article and locate Purge looks a lot like a nail; Victims of our own success. Section links are to the article itself; heading anchors were not verified. ([link](https://blog.cloudflare.com/instant-purge/))

Source facts [1]: Quicksilver provided centralized ingestion and global replication. Kafka buffering and batching later mitigated write pressure, adding delay.

![Original page 5, figure 4](diagrams/figure-04.png)

**Figure text:** Local ingress Core / Kafka Quicksilver Edge lookup

Analysis: reuse of an existing platform is often the correct early choice. The team avoids building its own distribution and storage service, and can ship a new capability sooner. But a configuration database optimized for fast reads and centralized writes may become a poor fit for a rapidly growing stream of purge events. There are three independent costs: the geographic detour, contention at the ingest point and retained history on every machine. More queue capacity addresses bursts but cannot remove the geographic detour or the long-term storage relationship.

Pause and explain why the old design was reasonable before growth. A good interview answer does not label a previous architecture bad merely because a newer architecture exists.



<!-- Original page 6 -->

SYSTEM DESIGN MASTERCLASS / DAY 005

## 5. Original article: coreless and local indexes

Reading checkpoint: Open the original article and locate Coreless purge proves useful; Flipping purge on its head. Section links are to the article itself; heading anchors were not verified. ([link](https://blog.cloudflare.com/instant-purge/))

Source facts [1]: Peer distribution first succeeded for URL purges. Flexible purges needed replacement storage. Engineers evaluated global, site-level and machine-level indexes, benchmarked databases and selected RocksDB.

Analysis: a global index introduces remote writes for cache insertions and evictions. A site-level index reduces geographic scope but still requires a database service sized for all machines in that site. A machine-local index has a natural upper bound: the disk capacity of its host. If the host disappears, the index describing its cache is no longer needed for serving that host. This is very different from losing an authoritative customer database.

![Original page 6, figure 5](diagrams/figure-05.png)

**Figure text:** Cache proxy Local socket Local index Disk files

The important sizing question is not simply how many purge requests arrive. Every cache insertion, replacement and eviction can modify metadata. Suppose a machine caches 500 objects/s and each object has three tags. At least 1,500 tag associations/s must be created, plus removals and other metadata changes. Benchmark the actual access pattern rather than assuming a database is fast because it has a good reputation.

### Design review

A local index trades centralized coordination for local consistency obligations. If a file is inserted but its metadata is missing, a tag purge could overlook it. If metadata remains after a file is evicted, the index wastes space and may point to nonexistent files. Production designs need reconciliation and carefully ordered updates. The article describes integration with cache lifecycle events, but does not disclose every crash-consistency mechanism.



<!-- Original page 7 -->

SYSTEM DESIGN MASTERCLASS / DAY 005

## 6. Original article: CacheDB and the results

Reading checkpoint: Open the original article and locate Putting it all together; The payoff; Benchmarks; What’s next?. Section links are to the article itself; heading anchors were not verified. ([link](https://blog.cloudflare.com/instant-purge/))

Source facts [1]: Rust-based CacheDB uses RocksDB, local pending operations and background deletion. Workers and Durable Objects distribute purges; CacheDB handles intra-site fan-out with Consul peer health information.

![Original page 7, figure 6](diagrams/figure-06.png)

**Figure text:** Ingress Workers / DO Site CacheDB Peer CacheDB

Analysis: a pending operation can prevent a stale hit before the disk cleanup finishes. This decouples freshness from physical deletion throughput. Local fan-out also lets the global distribution layer operate at site granularity rather than managing every machine directly. Consul provides service discovery and health information; health information alone does not prove that a message has been applied.

### Reported outcome [1]

Global P50 (median) fell from 1,570 ms in May 2022 to 149 ms in August 2024; the article reports a 10x storage saving. The measurement spans local ingress to completion across data centers. It is not a browser round-trip measurement or a worst-case guarantee.

The reduction is (1,570 − 149) / 1,570 = 90.5%. The speedup ratio is 1,570 / 149 = 10.54. These are two ways of describing the same comparison. The benchmark periods differ, so do not treat this as a controlled experiment isolating a single component.

The 2024 article planned broader plan availability and faster single-file purges. A separate official follow-up [2] announces availability of all purge methods to all customers. This does not establish that every earlier latency target was achieved. The exact tail-latency and failure recovery details are not established by the primary article.



<!-- Original page 8 -->

SYSTEM DESIGN MASTERCLASS / DAY 005

## 7. Trace a purge from start to finish

Teaching scenario: a shop updates product 101 from 2,000 to 1,500 rupees. Three sites cache its page. The shop commits the origin update before issuing a tag purge. This ordering matters: purging first could allow an edge to refill its cache with the old price.

![Original page 8, figure 7](diagrams/figure-07.png)

**Figure text:** Origin update Tag purge Site fan-out Local pending

At t=0 the origin update commits. At t=10 ms the purge enters the distribution service. Site A receives it at t=30, B at t=60 and C at t=180. These are invented timings. A request to B at t=40 may still receive the old price. At t=70, B sees the pending purge and fetches the new price even if its old file has not yet been deleted. The global logical completion time is 180 ms in this model.

### Failure scenario

Now suppose C is disconnected from the control network for 30 seconds. A and B can remain fresh, but C cannot know about the update from the purge alone. The system must decide whether to wait for C, report partial completion, retry, or prevent C from serving stale entries. A durable delivery log with per-site checkpoints is one possible design, not a claim about Cloudflare. A retry should be safe even if the original message was applied.

### Operational metrics to propose

Track ingress rate, queue age, per-site delivery lag, pending operation age, logical completion latency, physical deletion latency, index size and origin miss traffic. Alert on the age of the oldest pending purge rather than only the queue length: a single stuck operation can be important. Segment latency by ingress region and report percentiles as well as errors. Monitor origin load after broad purges to detect a cache stampede, where many requests simultaneously miss and fetch the same content.



<!-- Original page 9 -->

SYSTEM DESIGN MASTERCLASS / DAY 005

## 8. Practical lab and knowledge check

Run this Python 3 example locally. It models version-aware logical invalidation and deliberately separates it from physical cleanup. Versions are supplied by the test, not generated by a distributed clock.

```
class Edge:
    def __init__(self):
        self.cache = {}
        self.watermark = {}
    def put(self, key, version, value):
        if version > self.watermark.get(key, -1):
            self.cache[key] = (version, value)
    def purge(self, key, version):
        self.watermark[key] = max(
            version, self.watermark.get(key, -1))
    def get(self, key):
        v, value = self.cache.get(key, (-1, None))
        return value if v > self.watermark.get(key, -1) else None
```

```
edge = Edge()
edge.put('product', 6, 2000)
edge.purge('product', 7)
assert edge.get('product') is None
edge.put('product', 8, 1500)
edge.purge('product', 7)  # duplicate delivery
assert edge.get('product') == 1500
print('Checks passed')
Extend the lab to three edges. Delay one purge, send a duplicate and implement cleanup that
deletes only versions at or below the watermark. This model omits concurrency, persistence and
tag indexing.
```

### Questions — answer before turning the page

Q1. Why does a queue not solve sustained overload? Q2. Why is a global index unnecessary for a local cache? Q3. What is the difference between logical invalidation and deletion? Q4. If sites finish in 20, 50 and 400 ms, what is all-site completion? Q5. Why must retries be idempotent?



<!-- Original page 10 -->

SYSTEM DESIGN MASTERCLASS / DAY 005

## 9. Answers and reading coverage

Q1. Arrival rate above service rate grows backlog indefinitely. Q2. Each machine can index its own files; distribution reaches the machines. Q3. Logical invalidation blocks serving; deletion reclaims storage. Q4. 400 ms. Q5. An acknowledgment can be lost after successful application, so retries must not corrupt newer state.

### Interview practice

1. Design a global purge API. Authenticate and scope the request, distribute it through regional fan-out, maintain local indexes, apply logical invalidation before cleanup, define acknowledgment semantics, retry safely and measure completion. Explain how unavailable sites are handled.

2. Why not use a single central database? It simplifies coordination but can add network latency and a shared write bottleneck. Local indexes fit disposable cache data and bounded disk sizes; the trade-off is reliable broadcast and local metadata consistency.

3. How do you prevent an origin overload after purge? Coalesce identical misses, limit concurrent origin requests and consider staged refreshes where freshness permits. Never serve invalid content merely to improve hit rate unless the product explicitly permits that behavior.

### Coverage checklist

Across Days 004–005: introduction; Why cache and purge?; One-to-many purges on Cloudflare; Just in time; Purge looks a lot like a nail; Victims of our own success; Coreless purge proves useful; Flipping purge on its head; Putting it all together; The payoff; Benchmarks; What’s next? All substantive headings covered. The embedded video is optional.

### References and optional pre-reading

[1] Cloudflare, Instant Purge (24 Sep 2024). Primary source for all labeled company facts. [2] Cloudflare, all purge methods now available. Optional: Durable Objects overview; Kafka introduction; RocksDB overview. Supplementary documentation links are suggested reading, not independently reviewed in this run. ([link](https://blog.cloudflare.com/instant-purge/)) ([link](https://blog.cloudflare.com/instant-purge-for-all/)) ([link](https://developers.cloudflare.com/durable-objects/)) ([link](https://kafka.apache.org/documentation/)) ([link](https://rocksdb.org/))

Next case study: rotate to another company. Keep the mental model: identify the bottleneck, move work to the right place, define correctness and measure the result.


