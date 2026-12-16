# Day 006 — Original study guide

> Archived from the original lesson attachment (10 pages). Prose, examples and exercises are transcribed from that attachment; formatting and page-based navigation are adapted to Markdown. Diagrams are cropped directly from the original pages, not regenerated. [Primary engineering article](https://github.blog/engineering/architecture-optimization/the-bridge-to-agent-scale-git-infrastructure/).

<!-- Original page 1 -->

## DAY 006 / SYSTEM DESIGN MASTERCLASS

## GitHub at agent scale

How to reduce write coordination and separate storage from compute

4 December 2026 | Guided study: 55–70 minutes

Original article: The bridge to agent-scale Git infrastructure Eleanor White and Victoria Dye, October 21, 2026. [1] ([link](https://github.blog/engineering/architecture-optimization/the-bridge-to-agent-scale-git-infrastructure/))

After PostgreSQL replication and Cloudflare cache invalidation, we turn to a familiar developer tool: Git. The question is why a repository can become a bottleneck even when its branches are independent.

### Contents

02 Git objects and references

03 Concurrency, locks and queues

04 Replication, quorum and durability

05 Article: How we got here

06 Article: No repository left behind

07 Article: Scaling reads on their own

08 Article: What comes next; design review

09 Practice lab and questions

10 Answers and references



<!-- Original page 2 -->

## 1 / Git objects and references

A Git repository is not simply a folder on a server. Git stores objects: blobs contain file content, trees describe directory entries, and commits identify a tree and its parent history. An object identifier is derived from its contents. Changing the contents creates a different object rather than editing the existing object in place. A reference (ref) is a named pointer to an object, usually a commit. A branch is one kind of ref.

![Original page 2, figure 1](diagrams/figure-01.png)

**Figure text:** Branch main · ref · Commit C2 · parent C1 · Tree T2 directory · Blob B2 file bytes

Illustrative lookup: a ref points into immutable history.

Suppose main points to C1. Alice creates C2 and pushes it. The server receives missing objects, validates the update and changes main from C1 to C2 if allowed. Bob can create C3 on feature/bob without changing main. Both updates add objects, but they modify different pointers. This distinction is the key to the article.

### What a push must guarantee

A successful push should not publish a reference to missing objects. It must respect authorization and branch rules. Concurrent changes to the same ref need conflict handling. For example, if Alice and Bob both expect main to be C1, blindly assigning their new commits can lose one update. Compare-and-swap (CAS) means changing a value only if its current value matches an expected value. It is a useful mental model, not a claim about the exact old GitHub protocol.

Optional pre-reading: Git objects and Git references. Read until you can explain the difference between a commit and a branch. ([link](https://git-scm.com/book/en/v2/Git-Internals-Git-Objects)) ([link](https://git-scm.com/book/en/v2/Git-Internals-Git-References))



<!-- Original page 3 -->

## 2 / Concurrency, locks and queues

A lock grants exclusive access to a resource for a period of time. Serialization means operations occur one after another. If a whole repository is locked during a push, unrelated branches must wait. A finer-grained lock protects a smaller resource, such as a branch. This is safe only if the invariant being protected does not require broader coordination.

![Original page 3, figure 2](diagrams/figure-02.png)

**Figure text:** Push A · main · Push B feature · Push C feature2 · One lock one at a time

Coarse locking: all operations share a single serialized lane.

Imagine each write holds the lock for 75 milliseconds. The maximum idealized service rate is 1 / 0.075 = 13.3 writes per second. If 20 writes arrive every second, about 6.7 accumulate per second. After 30 seconds, approximately 200 are waiting, ignoring timeouts and rejection. Increasing CPU capacity alone may not fix a lock that spends most of its lifetime waiting for the network.

### Independent lanes

If four equally busy refs each have their own lock, the theoretical aggregate rate becomes 4 x 13.3 = 53.3 writes per second, assuming no other bottleneck. A single hot ref still has the original limit. This is not a GitHub benchmark. It is a model that explains why the distribution of traffic matters as much as the total traffic.

Round-trip time (RTT) is the time to send a message and receive its response. If a protocol requires three sequential round trips of 25 ms, the network alone contributes 75 ms. Parallel messages can overlap, but sequential protocol steps cannot. Distinguish latency of one push from throughput of many concurrent pushes.



<!-- Original page 4 -->

## 3 / Replication, quorum and durability

Replication maintains copies of information on multiple machines. Durability means acknowledged information survives the failures the system is designed to tolerate. Availability means the system can still serve requests. Consistency describes which values clients are permitted to observe. These goals are related but not interchangeable.

A quorum is a group of participants sufficient to make a decision under a protocol. With five replicas, a majority is three. Two majorities must overlap in at least one participant, but overlap alone is not a complete consensus protocol: ordering, failure handling and rules for accepting decisions are essential.

![Original page 4, figure 3](diagrams/figure-03.png)

**Figure text:** Writer request · Coordinator · protocol · Replicas A B C D E · Commit if rules met

Illustrative majority protocol; actual acknowledgment rules may be stricter.

Suppose response times are 5, 7, 9, 20 and 25 ms. A hypothetical majority-only wait can finish after 9 ms; waiting for all healthy replicas takes 25 ms. This difference matters even if the minimum required votes are identical. A slow replica can be healthy enough to remain in the protocol but slow enough to affect everyone.

### Storage versus compute

Compute is the processing capacity that validates requests, performs indexing and serves responses. Storage is where durable bytes reside. If every compute node owns a full durable copy, adding a reader can also increase write replication work. Object storage instead exposes named objects through a network interface. A compute node can use local cache for speed while durable bytes live elsewhere. This introduces network dependency and cache freshness problems, so separation is not free.



<!-- Original page 5 -->

## 4 / Article: How we got here

Read: How we got here in [1]. ([link](https://github.blog/engineering/architecture-optimization/the-bridge-to-agent-scale-git-infrastructure/#how-we-got-here))

Source facts [1]: Physical capacity constraints and agent traffic drove a staged Azure migration. GitHub reports that 99.99999% of repositories had an Azure copy; typically two of five replicas were there, serving roughly half of Git traffic. Spokes routes reads preferentially nearby.

### Why sequence the migration?

A migration changes failure domains, network distances and operational tooling. A redesign changes correctness assumptions and performance characteristics. Doing both at once makes it harder to identify which change caused a regression. A staged move can preserve the familiar storage protocol while validating new infrastructure. This is a general engineering interpretation of the sequencing decision, not a description of undocumented GitHub rollout gates.

![Original page 5, figure 4](diagrams/figure-04.png)

**Figure text:** Existing region · replicas · Copy data · validate · Cloud region · replicas · Shift traffic · gradually

Conceptual migration sequence; not an exact deployment runbook.

A Tier 0 service is a foundational service on which many other functions depend. Repository access supports activities such as reviewing changes and building software. If it fails, the effects can extend far beyond the original request. A migration plan should therefore track correctness, latency, error rate and remaining capacity, rather than simply count copied repositories.

### Reading checkpoint

Explain why 99.99999% of repositories having a cloud copy does not mean 99.99999% of traffic has migrated. Repository counts weight each repository equally; traffic counts weight busy repositories more heavily. A tiny set of very active repositories can dominate the remaining engineering challenge.



<!-- Original page 6 -->

## 5 / Article: No repository left behind

Read: No repository left behind in [1]. ([link](https://github.blog/engineering/architecture-optimization/the-bridge-to-agent-scale-git-infrastructure/#no-repository-left-behind))

Source facts [1]: Cross-region RTT was about 25 ms. Spokes waits for healthy replicas despite needing majority agreement. Repository-wide serialization is being narrowed to refs; internal tests showed 3–4x throughput for disjoint-ref writes.

### Before and after

![Original page 6, figure 5](diagrams/figure-05.png)

**Figure text:** All branch writes Repository lock Replica protocol

Before: unrelated reference changes queue behind the same lock.

![Original page 6, figure 6](diagrams/figure-06.png)

**Figure text:** Branch A writes Ref A lock Replica protocol

After: branch A has its own serialization scope.

![Original page 6, figure 7](diagrams/figure-07.png)

**Figure text:** Branch B writes Ref B lock Replica protocol

Branch B can overlap branch A, subject to shared resource limits.

The change is not equivalent to removing consistency. GitHub describes a requirement that once a reference update is accepted, subsequent observations must not return an older reference state. This is a statement about the order of updates, not the age of commit contents: a force push can deliberately point to an earlier commit. A per-ref protocol can preserve this ordering without requiring unrelated refs to share one lock.

The previous numerical example explains why latency may remain while throughput improves. A 75 ms push still takes 75 ms in an empty lane. Under contention, however, waiting behind unrelated operations disappears. Same-ref contention, shared disk, CPU and network capacity remain possible limits. The reported test improvement is not a universal multiplier or proof of completed migration.



<!-- Original page 7 -->

## 6 / Article: Scaling reads on their own

Read: Scaling reads on their own in [1]. ([link](https://github.blog/engineering/architecture-optimization/the-bridge-to-agent-scale-git-infrastructure/#scaling-reads-on-their-own))

Source facts [1]: Read/write ratios commonly span 100–1,000. An ephemeral virtual writer streams to Azure Blob Storage as a quorum participant and batches disjoint updates. Virtual readers warm caches outside quorum. Background reconciliation initially limits eligible reads.

![Original page 7, figure 8](diagrams/figure-08.png)

**Figure text:** Push Virtual writer quorum member · Blob Storage durable bytes

Write-side bridge. Other quorum members are omitted for clarity.

![Original page 7, figure 9](diagrams/figure-09.png)

**Figure text:** Read request Virtual reader · local cache · Blob Storage source of truth

Read-side compute can scale without adding a voting replica.

Ephemeral means a compute instance can disappear without losing the authoritative persistent state. Cache warming means fetching enough data to serve requests efficiently. Reconciliation means comparing local state with authoritative state and bringing it up to date. A reader that reconciles in the background may be behind when a request arrives. Moving the check into the request path can improve freshness, but adds latency and storage requests.

Consider a hypothetical 20 writes per second and 500 reads per write: 10,000 reads per second. If each reader handles 2,000 reads per second, five readers are needed at full utilization, or more for headroom. Adding readers outside the write quorum avoids making every write wait for those readers. It does not remove storage bandwidth or cache warming costs.

Failure scenario (illustrative): if a reader disappears, route to another reader or create one and warm it. If object storage is unreachable, a writer must not acknowledge a write that requires durability there. The precise retry, timeout and recovery policies are not disclosed in the article.



<!-- Original page 8 -->

## 7 / Article: What comes next

Read: What comes next in [1]. ([link](https://github.blog/engineering/architecture-optimization/the-bridge-to-agent-scale-git-infrastructure/#what-comes-next))

Source facts [1]: Spokes also handles routing and background maintenance. Full-copy quorum coordination still limits writes; immutable objects offer a path toward ordering only reference state. The article describes an intermediate architecture, not a completed final rollout.

Compaction reorganizes stored objects into more efficient representations, reducing the overhead of accessing many small files. Garbage collection removes objects no longer reachable under the system’s retention rules. Neither should be confused with deleting a branch pointer: old objects may still be needed by other references or in-flight requests. Moving maintenance to independent workers can protect request latency, but requires careful coordination to avoid deleting data still in use.

### Engineering design review

Ask what must be ordered, what can be parallelized, and what must survive a crash. A repository-wide lock is simple but coarse. Per-ref coordination increases concurrency but requires precise boundaries for operations touching multiple refs. Object storage can reduce dependence on full-copy replicas, but makes network I/O and cache correctness important. The next architecture must solve those remaining problems, not merely increase server count.

Coverage: all four substantive headings of the October 21 article are addressed in this lesson. The November 5 follow-up, Inside GitHub’s new Git storage architecture [2], is a separate reading for the next lesson. Its limited-preview status is not evidence of universal deployment. ([link](https://github.blog/engineering/architecture-optimization/inside-githubs-new-git-storage-architecture/))



<!-- Original page 9 -->

## 8 / Practice lab and questions

Spend 15 minutes on this paper exercise or implement it in Python. Model four writes arriving at time zero, each taking 75 ms. The refs are A, B, A, C. Compare a single repository lock with one lock per ref. Record the completion time for each operation and the total makespan (time until all work finishes).

```
refs = ["A", "B", "A", "C"]
for mode in ["repo", "ref"]:
    free = {}
    done = []
    for ref in refs:
        key = "all" if mode == "repo" else ref
        finish = free.get(key, 0) + 75
        free[key] = finish
        done.append(finish)
    print(mode, done, max(done))
This is a deterministic queue model, not a real concurrent Git implementation. Extend it by giving
all four writes the same ref. Then add a shared resource with limited capacity. Observe when the
advantage disappears.
```

### Knowledge checks

1. Why does a commit object not need the same update semantics as a branch pointer? 2. Why can a majority protocol still be slow when a healthy replica is distant? 3. What does a 3–4x throughput improvement not tell you? 4. Why might a virtual reader be unsuitable for a freshness-sensitive read?

### Interview questions

A. Design a service that supports thousands of independent document updates. How would you choose the lock granularity? B. How can storage and compute separation help read-heavy systems? C. How would you validate a migration that changes network latency but must preserve correctness?



<!-- Original page 10 -->

## 9 / Answers and references

Lab: repository lock completion times: 75, 150, 225, 300 ms. Per-ref locks: 75, 75, 150, 75 ms. Makespan falls from 300 to 150 ms in this example. All writes on one ref still take 300 ms. Shared resource limits can reduce the gain.

Knowledge checks: 1. Objects are immutable; a pointer is mutable and needs ordered updates. 2. The protocol may wait beyond the minimum quorum, and network steps can be sequential. 3. It does not establish production rollout, same-ref performance, tail latency or universal capacity. 4. Its cached reference state may not yet reflect a committed update.

Interview A: identify invariants and conflicts first. Serialize operations on the same logical document, use version checks to prevent lost updates, and coordinate multi-document transactions explicitly. Measure skew and contention before adding complexity.

Interview B: keep durable bytes in shared storage and scale reader compute independently. Use caches for repeated access, define freshness requirements, and plan for storage failures and cold starts. Do not claim the separation eliminates all write costs.

Interview C: establish a baseline, replay representative traffic, validate data and reference invariants, observe error rates and latency percentiles, stage traffic movement and define rollback criteria. Test slow and unavailable replicas separately.

### References and study boundaries

[1] White, E. and Dye, V. (21 October 2026). The bridge to agent-scale Git infrastructure. GitHub Engineering. Full accessible article reviewed. Section-specific links appear throughout this lesson. ([link](https://github.blog/engineering/architecture-optimization/the-bridge-to-agent-scale-git-infrastructure/))

[2] Raman, K. and Celenza, B. (5 November 2026). Inside GitHub’s new Git storage architecture. Follow-up, not analyzed in full today. ([link](https://github.blog/engineering/architecture-optimization/inside-githubs-new-git-storage-architecture/))

All diagrams, queue calculations and failure exercises are teaching models. The article does not specify complete protocol internals, exact failure policies or production rollout dates for each change. Today’s selection rotates to GitHub after completing the earlier OpenAI and Cloudflare lessons; it is not an exhaustive ranking of all ten blogs.


