# Day 007 — Original study guide

> Archived from the original lesson attachment (9 pages). Prose, examples and exercises are transcribed from that attachment; formatting and page-based navigation are adapted to Markdown. Diagrams are cropped directly from the original pages, not regenerated. [Primary engineering article](https://github.blog/engineering/architecture-optimization/inside-githubs-new-git-storage-architecture/).

<!-- Original page 1 -->

DAY 007 / 01

## GitHub Rubicon: storage architecture at agent scale

System Design Masterclass | 5 December 2026 | Suggested study time: 60–70 minutes

Primary reading: Inside GitHub’s new Git storage architecture Karthik Raman and Brian Celenza, November 5, 2026 [1]. ([link](https://github.blog/engineering/architecture-optimization/inside-githubs-new-git-storage-architecture/))

Yesterday we learned why independent branch updates should not block each other. Today we follow that idea into a complete storage design: separate immutable data from mutable pointers, then separate request processing from maintenance. The OpenAI database case study is already complete, so this is a continuation of GitHub rather than a restart.

### Contents and study route

2 Git objects, packs and references (8 min)

3 Conditional writes, quorum and versions (8 min)

4 Storage, caches and maintenance (7 min)

5 Source analysis: scale and Rubicon (10 min)

6 Source analysis: reference coordination (10 min)

7 Source analysis: compaction and roadmap (10 min)

8 Practical lab and knowledge checks (10 min)

9 Answers, interview preparation and references (7 min)

Reading convention: [1] identifies reported source facts. All numerical exercises and diagrams are illustrative unless explicitly described as reported. Read the linked article alongside pages 5–7; this guide supplies the reasoning, not a reproduction of the article.



<!-- Original page 2 -->

DAY 007 / 02

## Foundation: what does a Git server store?

A Git repository is more than a folder of current files. A blob stores file contents, a tree describes directory entries, and a commit identifies a tree and usually one or more parent commits. Objects are identified by hashes derived from their type and content. Changing content creates a different object rather than modifying the existing one. A branch reference is a mutable name pointing to a commit.

![Original page 2, figure 1](diagrams/figure-01.png)

**Figure text:** File content · blob B · Directory · tree T · Snapshot · commit C · Branch · main -> C

Teaching diagram; simplified, not an exact production topology.

The arrows above show the conceptual construction order; actual commit objects point to trees and trees point to blobs. Suppose main points to C1. You edit a file and create C2. Git can reuse unchanged objects, create the changed objects and finally move main from C1 to C2. The branch name is small but important: it determines which history a reader sees.

### Why packs exist

Storing each object as a separate file creates filesystem overhead. A pack groups many Git objects into one file and may compress similar objects using deltas. A pack index helps find an object by its identifier without scanning the whole pack. A manifest is a catalog of the packs currently belonging to a repository. Connectivity checking verifies that the object graph required by a proposed update is available.

Imagine 100 agents each produce a 200 KB pack. The incoming data is 20 MB, while 100 branch pointers of 100 bytes each total only 10 KB. These are made-up sizes, but they reveal a useful distinction: transferring and validating large data need not be coupled to agreeing on a tiny pointer.

### Check your mental model

If two agents create different commits on different branches, the new objects can coexist. If both change the same branch from the same starting commit, the server needs a rule to prevent one update silently overwriting the other. This is a concurrency problem, not a compression problem.



<!-- Original page 3 -->

DAY 007 / 03

## Foundation: conditional updates and agreement

Compare-and-swap (CAS) means change a value only if it still equals the expected value. Suppose main points to C1. Alice requests C1 -> C2 and Bob requests C1 -> C3. If Alice succeeds first, Bob must fail the comparison because main now points to C2. Bob can fetch and decide how to reconcile. CAS avoids lost updates without forcing every independent branch to wait.

![Original page 3, figure 2](diagrams/figure-02.png)

**Figure text:** Read · main = C1 · Compare · expected C1 · Commit · main = C2 · Reject rival · expected C1

Teaching diagram; simplified, not an exact production topology.

### Quorum and consensus

A quorum is a subset large enough to satisfy an agreement rule. In a teaching example with three replicas, a majority is two. Two different majorities must overlap. That overlap is useful, but majority counting alone is not a complete consensus protocol: a real implementation also needs rules for ordering, leadership or equivalent coordination, and recovery. If only one replica is reachable, a majority-based writer cannot safely acknowledge a new commit under this model.

### Version checks and logs

A log records changes in order. A log sequence number (LSN) identifies a position in that history. If a cached repository view has version 42 and the authoritative version is 42, there is no need to reload its reference metadata. If the authoritative version is 45, the cache needs to refresh. This resembles the earlier PostgreSQL lesson on ordered changes, but a Git reference log is not PostgreSQL WAL.

Worked example: 10,000 reads per second, 99% unchanged. If an unchanged check costs 1 unit and refreshing costs 20 units, total cost is 9,900 + 2,000 = 11,900 units per second instead of 200,000 for unconditional refresh. This is a simplified cost model, not a benchmark. Version checking itself still consumes capacity.



<!-- Original page 4 -->

DAY 007 / 04

## Foundation: storage and maintenance

Object storage provides access to data by key, rather than requiring an application to own a particular disk. Durable storage is intended to survive compute failures. A cache is a replaceable copy used to speed up access. A worker with a disposable local cache can be replaced without losing authoritative data, provided every acknowledged update has been persisted elsewhere.

### Compaction and garbage collection

Compaction combines small storage units into fewer larger ones while preserving their logical contents. Garbage collection (GC) removes data that is no longer needed under the system’s retention and reachability rules. They are not the same: a compacted pack must retain the objects in its inputs, while garbage collection may remove unreachable objects after safety checks.

![Original page 4, figure 3](diagrams/figure-03.png)

**Figure text:** Small packs · A, B, C · Merge · build D · Validate · same objects · Publish · retire inputs

Teaching diagram; simplified, not an exact production topology.

A lease grants a worker temporary ownership of a task. A shard is a partition of work or data. If four workers each compact a different shard, they can proceed independently. In a robust design, a worker that loses its lease must not publish stale work; fencing or equivalent validation may be needed. The exact lease recovery protocol is not disclosed in the article.

### Worked capacity example

Suppose 1,000 new packs arrive each second. A worker merges 20 packs into one, completing 10 merges per second. Its net reduction is 190 packs per second. Six workers could remove 1,140 net packs per second, enough in this idealized model. Five remove 950, leaving a backlog growing by 50 packs per second. Real capacity depends on bytes, compression cost, storage bandwidth and repeated merging.

The lesson from OpenAI and Cloudflare applies here: background work can compete with foreground traffic. Isolating it makes capacity easier to reason about, but shared storage can still become a bottleneck.



<!-- Original page 5 -->

DAY 007 / 05

## Source analysis: scale and Project Rubicon

Reading checkpoint [1]: Building for agent scale (locate this heading in the article). ([link](https://github.blog/engineering/architecture-optimization/inside-githubs-new-git-storage-architecture/))

Reported [1]: One repository grew from 44 million daily requests in March to 181 million in May 2026. Internal tests reached 7,200 pushes/second with 5,000 concurrent agents. These are test results, not a platform-wide service guarantee.

GitHub distinguishes growth across repositories from growth inside one repository. This use of vertical scale is about a single repository’s workload, not necessarily buying a larger server. Partitioning repositories helps the first problem but cannot split the work of one exceptionally busy repository by itself. Continuous integration (CI), deployments and other agents also read after pushes, so write growth amplifies read demand.

Illustration: 500 pushes/s each trigger 8 fetches. That produces 4,000 additional reads/s. If agents wait for a push to finish before continuing, reducing commit latency also improves their workflow. A system must therefore handle both throughput and latency, not simply store more bytes.

Reading checkpoint [1]: Introducing “Project Rubicon” (locate this heading in the article). ([link](https://github.blog/engineering/architecture-optimization/inside-githubs-new-git-storage-architecture/))

Reported [1]: Spokes routes requests to replaceable virtual replicas. Azure Blob Storage holds packs; Ref-CAS maintains references and the manifest. Separate workers perform maintenance.

![Original page 5, figure 4](diagrams/figure-04.png)

**Figure text:** Git / API · client · Spokes · routing · Virtual replica · cached compute · Durable state · Blob + Ref-CAS

Teaching diagram; simplified, not an exact production topology.

Write path: validate and index incoming data, persist its pack, then publish the manifest and reference changes together. Read path: check the cached version, obtain required data if missing, then serve. The key invariant is that published pointers must resolve to durable objects. If compute dies after upload but before publication, the pack may be unreferenced; it must not appear as a successful branch update. If it dies after commit but before replying, the client may need to verify the outcome before retrying. These are inferred failure scenarios, not reported incidents.



<!-- Original page 6 -->

DAY 007 / 06

## Source analysis: the reference bottleneck

Reading checkpoint [1]: Minimizing coordination: mutating reference state at high throughput (locate this heading in the article). ([link](https://github.blog/engineering/architecture-optimization/inside-githubs-new-git-storage-architecture/))

Reported [1]: A single conditional-write blob prototype reached mid-hundreds of writes/s. Partitioning reference blobs improved write concurrency but made readers check every partition. Ref-CAS uses quorum-backed conditional updates, per-reference locking and repository versions; reference-only operations reached tens of thousands per second.

### Why the prototypes were not enough

A single shared metadata object behaves like a narrow doorway. Even if the payload is small, every update competes for the same conditional-write slot. Assume a round trip of 20 ms and a batch of 10 updates. The idealized ceiling is 50 batches/s or 500 updates/s. Batching increases throughput but may add waiting time. These values are hypothetical, not the prototype configuration.

Partitioning the metadata into eight independent keys could improve write concurrency. But a reader checking the whole repository must now contact eight keys. If seven respond in 5 ms and one takes 80 ms, a parallel read still takes at least 80 ms. If reads dominate, a design that makes every read more expensive can be a poor overall trade.

### Why Ref-CAS changes the shape of the problem

The important move is to coordinate small mutable metadata separately from large immutable data. A version check provides a cheap common read path; disjoint branch updates need not hold one repository-wide lock. A hot branch can still contend. Multi-reference updates also need atomicity across the touched references. The article does not specify the full consensus algorithm, quorum size or isolation implementation, so do not assume Raft or a particular replica count.

Failure reasoning: if a pack upload fails, publication must not proceed. If the reference transaction fails because its expected value is stale, the writer must reconcile rather than blindly retrying with a new expected value. If a metadata quorum is unavailable, correctness may require delaying writes. These are general design implications.



<!-- Original page 7 -->

DAY 007 / 07

## Source analysis: maintenance and future work

Reading checkpoint [1]: Decoupling storage from compute: compaction at thousands of writes per second (locate this heading in the article). ([link](https://github.blog/engineering/architecture-optimization/inside-githubs-new-git-storage-architecture/))

Reported [1]: Leased shards collect packs into segments, seal them, merge and validate objects, publish replacements, then remove inputs in a later transaction. Cleanup follows. GitHub reports stable latency as writes rise in testing.

Previously, maintenance competed with serving work on each replica. In the new design, a dedicated worker can compact shared durable data once instead of repeating the same job on every serving replica. Publishing new packs before removing old ones creates an overlap during which readers can still find objects. A failure after publication but before retirement may temporarily leave extra packs, which is preferable to missing objects. Exact cleanup grace periods and reader protection mechanisms are not given.

### What comes next

Reading checkpoint [1]: What comes next (locate this heading in the article). ([link](https://github.blog/engineering/architecture-optimization/inside-githubs-new-git-storage-architecture/))

Reported [1]: Limited private preview at publication; wider rollout planned for early 2027. Roadmap includes finer-grained reads, specialized packs, partial/global replicas, prepared views, scale-to-zero, clone-free agent operations, atomic commits, event streams and Git improvements.

These are plans, not evidence of universal deployment. Think of partial replicas as avoiding unnecessary downloads, prepared views as moving repeated computation ahead of requests, and scale-to-zero as trading idle cost for cold-start delay. Global placement raises consistency and network questions. Event streams can reduce polling but require delivery and replay semantics. The article also discusses lighter clones, faster history traversal and removing hidden scaling costs in Git itself.

Coverage checklist: introduction; Building for agent scale; Introducing Project Rubicon; Minimizing coordination; Decoupling storage from compute; What comes next (architecture, agent operations and Git). All substantive headings are covered. No specific production incident is described in this article; the failure examples here are teaching scenarios.



<!-- Original page 8 -->

DAY 007 / 08

## Practical lab and knowledge checks

Run this Python 3 example locally. It models the publication invariant and conditional updates without networking or actual Git objects. First predict each output, then run it. It is deliberately single-threaded: a production implementation would need atomic transactions and durable storage.

```
packs = set()
refs = {"main": "C1", "feature": "C1"}
version = 0
```

```
def publish(branch, expected, new, pack):
    global version
    if pack not in packs:
        return "missing pack"
    if refs[branch] != expected:
        return "conflict"
    refs[branch] = new
    version += 1
    return "ok"
```

```
packs.update(["P2", "P3"])
print(publish("main", "C1", "C2", "P2"))
print(publish("main", "C1", "C3", "P3"))
print(publish("feature", "C1", "C3", "P3"))
print(publish("main", "C2", "C4", "P4"))
print(refs, version)
```

### Questions (answer before turning the page)

1. Why can immutable objects be uploaded independently but branch pointers cannot always be updated independently? 2. With 800 pushes/s and 6 fetches per push, what extra read rate results? 3. Why can partitioning a metadata blob make reads slower? 4. What happens if a worker deletes input packs before publishing replacements? 5. What is the difference between a reported benchmark and a production guarantee?



<!-- Original page 9 -->

DAY 007 / 09

## Answers and interview preparation

Lab: ok, conflict, ok, missing pack; final refs are main=C2 and feature=C3, version=2. The model does not validate actual object connectivity or simulate concurrent execution. Extend it with a manifest and a lock around the compare-and-update operation; test that a failed comparison does not change the manifest or version.

Knowledge checks: 1. Objects are content-addressed and immutable; conflicting pointer changes require ordering. 2. 4,800 reads/s. 3. Readers may need to check all partitions, increasing work and exposure to slow responses. 4. Readers may lose access to still-referenced objects. 5. A benchmark describes a particular tested workload; a guarantee requires a defined service objective and evidence across relevant workloads and failures.

### Three interview questions

How would you scale writes to a busy repository? Separate immutable payload storage from mutable metadata. Validate and persist payloads before atomically publishing references. Coordinate only conflicting updates. Measure hot-reference contention, metadata capacity and storage bandwidth before adding workers.

How can a disposable worker serve correct reads? Keep authoritative state outside the worker. Validate its cached version and retrieve missing data. Define the consistency requirement and avoid serving a stale view when freshness is mandatory. Expect cold-cache latency after replacement.

How do you safely compact while reads continue? Build replacement data separately, verify equivalence, publish it before retiring inputs, and defer deletion until readers cannot depend on the old data. Use leases or equivalent coordination and make recovery idempotent. Monitor backlog and foreground latency.

### References and optional pre-reading

[1] Raman & Celenza, 5 Nov 2026. Inside GitHub’s new Git storage architecture. Primary source; read all five sections. [2] Pro Git: Git Objects — blobs, trees, commits. [3] Pro Git: Packfiles — compression and indexes. [4] Azure Blob concurrency documentation — conditional writes and leases. ([link](https://github.blog/engineering/architecture-optimization/inside-githubs-new-git-storage-architecture/)) ([link](https://git-scm.com/book/en/v2/Git-Internals-Git-Objects)) ([link](https://git-scm.com/book/en/v2/Git-Internals-Packfiles)) ([link](https://learn.microsoft.com/en-us/azure/storage/blobs/concurrency-manage))

Revision: Coordinate only what must agree. Keep durable data independent of replaceable compute. Isolate maintenance, but measure shared bottlenecks.


