# Day 011 — Original study guide

> Archived from the original lesson attachment (9 pages). Prose, examples and exercises are transcribed from that attachment; formatting and page-based navigation are adapted to Markdown. Diagrams are cropped directly from the original pages, not regenerated. [Primary engineering article](https://netflixtechblog.com/how-and-why-netflix-built-a-real-time-distributed-graph-part-3-querying-the-graph-with-grpc-0f3468349607).

<!-- Original page 1 -->

## Day 011 | Netflix graph query serving

SYSTEM DESIGN STUDY GUIDE • 9 December 2026 • Suggested study time: 60–70 minutes, including reading and exercises.

Primary reading [1]: How and Why Netflix Built a Real-Time Distributed Graph: Part 3 — Querying the graph with gRPC execution API. Nilesh Mishra and Ajit Koti, August 7, 2026. Read the original alongside this guide. ([link](https://netflixtechblog.com/how-and-why-netflix-built-a-real-time-distributed-graph-part-3-querying-the-graph-with-grpc-0f3468349607))

The previous lessons covered event ingestion and graph storage. Today we study the read path: how a service turns relationships stored across machines into a useful answer without spending all its time waiting for networks.

### Contents and study route

2 — Graphs, adjacency and traversal (8 min)

3 — RPC, asynchronous I/O and capacity (8 min)

4 — Source analysis: needs, choices and architecture (read alongside article)

5 — Source analysis: request, storage and traversal

6 — Source analysis: concurrency, filtering and caching

7 — Results, failure analysis and revision

8 — Practical lab and exercises (12 min)

9 — Solutions and interview questions (8 min)

Evidence convention: [1] identifies reported facts. All other diagrams, timings, algorithms and scenarios are teaching examples, not Netflix production specifications. Section names are reading locators; direct section anchors are not verified.



<!-- Original page 2 -->

## 1 | Graph fundamentals

A graph is a collection of nodes (entities) and edges (relationships). A node might represent an account, profile or movie. An edge may carry a timestamp or other properties. A hop is one traversal of an edge. The frontier is the set of nodes currently waiting to be expanded.

![Original page 2, figure 1](diagrams/figure-01.png)

**Figure text:** Account A Profile P Movie M

An adjacency list stores neighbors grouped by source node and relationship type. For example, A: has_profile -> [P1, P2]. A lookup by source and type can avoid scanning unrelated relationships. A relational database with a suitable composite index can also support this access pattern; graph semantics do not require a specialized graph database.

### Breadth-first search (BFS) versus depth-first search (DFS)

BFS expands all nodes at one distance before advancing. DFS follows one branch before returning to siblings. Both can visit the same graph in O(V+E) time when implemented with a visited set, but distributed latency depends on network scheduling, not just algorithmic complexity. BFS creates opportunities to batch independent reads; DFS can use less frontier memory on wide graphs. A visited set must respect query semantics: two paths to the same node may carry distinct information.

### Worked example: frontier explosion

If each node has 20 distinct neighbors, three hops can yield 20, 400 and 8,000 nodes. A limit of five neighbors per node reduces those maxima to 5, 25 and 125. This changes the answer, not merely performance: a caller must understand whether results are truncated. Cycles, duplicates and filters can reduce actual counts.

Checkpoint: draw an account with two profiles, each with three movies. List the frontiers in order. Then ask whether returning unique movies loses information about which profile watched them.



<!-- Original page 3 -->

## 2 | Remote calls and asynchronous execution

A remote procedure call (RPC) lets a client invoke an operation on another service. gRPC commonly uses Protocol Buffers to define typed requests and responses and HTTP/2 for transport. It supports unary and streaming calls. A traversal request can describe several dependent steps rather than requiring the client to issue each step separately.

![Original page 3, figure 2](diagrams/figure-02.png)

**Figure text:** Client Query engine Storage API Database

Network round-trip time is the time for a request and response to cross the network. A server-side traversal removes repeated client-to-service round trips, but storage dependencies still exist. If a profile ID is unknown, its history cannot be requested until the ID is discovered.

### Concurrency is not the same as parallelism

Concurrency means multiple operations are in progress. Parallelism means work executes simultaneously. An asynchronous operation returns a future or promise representing a result that will arrive later. A worker can handle another task while a network call is outstanding. CPU-heavy work still consumes CPU; blocking calls hidden inside async functions can exhaust workers.

### Worked example: latency and capacity

Suppose an account lookup takes 8 ms and four independent profile lookups take 12, 15, 20 and 10 ms. Sequential storage time is 65 ms; ideal concurrent time is 8 + 20 = 28 ms. With a 10 ms client round trip and 5 ms assembly, totals become 80 and 43 ms. These omit queueing and assume independent calls and sufficient capacity.

Little’s law: average in-flight work = arrival rate × average time in system. At 2,000 requests/s and 50 ms mean latency, roughly 100 requests are in flight. If each issues four concurrent storage reads, the instantaneous storage demand may be much larger. A concurrency limit caps outstanding work; a rate limit caps arrivals per time interval.

Optional reading: gRPC introduction. ([link](https://grpc.io/docs/what-is-grpc/introduction/))



<!-- Original page 4 -->

## 3 | Reading the source: problem and design

### Introduction / The Real World Needs

[1] Netflix contrasts wide single-hop lookups with deeper dependent traversals. Its RDG is a derived graph, not the authoritative record.

A device lookup might examine many relationships for one account. A viewing-history query must discover profiles before looking up their content. Width drives I/O volume and memory; depth imposes sequential dependency. An API that only offers individual neighbor lookups pushes planning and repeated network calls onto every client.

### Design Constraints and Key Choices

[1] The design combines breadth-first traversal, asynchronous execution, selective EVCache use, optional fail-open enrichment and eventual consistency.

These decisions reinforce one another. BFS exposes independent work; async I/O allows it to remain outstanding without dedicating a thread to each request. Selective caching reduces repeated storage work. Optional metadata prevents unrelated services from becoming mandatory dependencies. Eventual consistency reduces coordination, but a recently changed relationship may be absent or stale. An authorization decision requiring immediate revocation should consult an authoritative system instead.

### Architecture Overview / Executing Queries Efficiently

![Original page 4, figure 3](diagrams/figure-03.png)

**Figure text:** gRPC service Execution engine Storage layer KVDAL

![Original page 4, figure 4](diagrams/figure-04.png)

**Figure text:** Execution engine Enrichment External service

[1] The serving design separates query execution, storage abstraction and enrichment. The storage layer handles adjacency streaming and node caching.

The separation allows the engine to reason about traversal without knowing physical database details. It also provides a natural place for storage metrics and admission control. Compare a hypothetical client-driven implementation with server-side planning: the former is simpler to expose but duplicates logic in clients; the latter centralizes optimization and creates a service that must be protected from expensive requests.

Reading checkpoint: identify the two workload shapes in the article and explain why optimizing only one would be insufficient.



<!-- Original page 5 -->

## 4 | Reading the source: steps 1–3

### Step 1: Reading the Request: Deciding What the Query Really Wants

[1] The engine resolves query limits and filters before storage access.

A teaching request could contain root=A, hops=[has_profile, watched], lookback=30 days, max_edges=10. Validation should reject unsupported edge types and excessive depth before work begins. A plan specifies the next edge type, filtering rules and bounds. A limit on returned edges is not necessarily a limit on examined edges: sparse matches may still require many reads.

### Step 2: Reading from Storage: Direct Lookups and Streaming Fan-Out

[1] Adjacencies are retrieved incrementally in batches of 100 in the article’s example.

Suppose a profile has 500 edges and the query needs five matches. If the first batch contains five qualifying edges, the engine can stop after 100 examined records, avoiding four more batches. If matches are rare, it may examine all 500. Streaming limits memory only if the consumer processes and releases batches instead of accumulating them all. Early termination is valid only when ordering and query semantics permit it.

### Step 3: Traversal Execution: Walking the Graph Level by Level

![Original page 5, figure 5](diagrams/figure-05.png)

**Figure text:** A P1 + P2 M1 + M2 + M3

The engine discovers the profile frontier and then expands its members concurrently. It cannot eliminate the dependency between levels. The ideal latency is approximately the sum of the slowest operation in each level, plus processing, queueing and response overhead. Batching and streaming can require multiple calls per level, so one round per hop is an idealization.

Checkpoint: read the source’s viewing-history example. Explain why a single gRPC request is not the same as a single database request. Identify where the timestamp and title filters apply.



<!-- Original page 6 -->

## 5 | Reading the source: steps 4–6

### Step 4: Parallel Execution: Doing Many Things at Once, Safely

[1] Dedicated pools and adaptive concurrency control protect dependencies; enrichment failures need not fail the core response.

Imagine a limit of 100 outstanding operations. A controller raises it to 101 after healthy observations, then cuts it to 70 when timeouts rise. This illustrative additive-increase/multiplicative-decrease pattern probes capacity cautiously. It is not a complete production controller: measurement intervals, hysteresis, fairness and queue bounds matter. A bounded queue and deadline prevent unlimited waiting. Separate pools reduce interference but still share network and CPU resources.

### Filtering and caching (steps 5 and 6 in the article roadmap)

[1] Filter precedence spans application defaults, global, depth and edge-type settings. Stable popular nodes are cached preferentially.

For example, default lookback=30 days, depth-two limit=20, watched-edge limit=5. Resolve the effective policy before reading. Do not let client overrides bypass server safety ceilings. Filtering near storage reduces transfer and assembly; whether a predicate can be pushed into a physical database query depends on its schema and indexes.

TTL means time to live. A cache entry expires after its configured duration. A stable movie description might tolerate a longer TTL than a rapidly changing viewing edge. Graph retention is distinct: it governs how long the underlying relationship exists. Caching data about to disappear can waste memory or return stale data unless expiration is coordinated.

Worked example: 10,000 node lookups/s at a 75% hit rate leave 2,500 misses/s, a fourfold reduction in node-storage calls assuming one read per miss. This does not imply a fourfold reduction in total graph traffic, because edge reads and enrichment may remain unchanged.

Source limitation: the retrieved original jumps from Step 4 to The Payoff; steps 5–6 are announced and discussed elsewhere in the article. This guide does not invent missing standalone sections.



<!-- Original page 7 -->

## 6 | Results and operational reasoning

### The Payoff / What We Learned Along the Way

[1] Reported scale: 8 billion nodes, 150 billion edges; single-hop P50 15–30 ms and P99 below 100 ms; three-hop P99 100–150 ms. The service uses 16–24 threads across pools; node cache hits reach 70–80%.

P50 is the median; P99 is the latency at or below which 99% of observations fall. Neither is a maximum. At 10,000 requests, roughly 100 may exceed the P99 threshold. Do not add individual component P99s and call the result end-to-end P99: correlations and the distribution of maxima matter.

The article describes lessons from overly broad caching, custom filter changes and difficult async debugging. Stage-level measurements help distinguish storage delay from validation, enrichment and assembly. The reported results are not a guarantee for arbitrary graph queries. No exact hardware sizing, full limiter algorithm or future rollout schedule is established here.

### Closing: Principles for Distributed Systems

The general lesson is to control work before trying to accelerate it. A query plan with bounded frontiers, early filtering and limited concurrency can reduce both latency and overload risk. These techniques also apply to recommendation systems, dependency maps and fraud investigation tools.

### Failure walkthrough (illustrative, not a reported incident)

A storage replica slows down. Outstanding reads accumulate, so the limiter reduces admissions. A request deadline expires before all required graph data arrives; the service should return an explicit error or documented partial result, not silently claim completeness. If only optional metadata fails, a core graph result can still be useful. Track queue time, in-flight reads, timeouts, cache hits, examined versus returned edges, and latency by depth. Retry only within a bounded budget; retries can amplify overload.



<!-- Original page 8 -->

## 7 | Lab and exercises

Run this small Python program. It models bounded BFS over an in-memory graph, not gRPC or distributed storage. Change the limit and observe the result. Allow 12 minutes.

```
graph = {"A": ["P1", "P2"],
         "P1": ["M1", "M2", "M3"],
         "P2": ["M2", "M4"]}
frontier = ["A"]
for depth in range(2):
    next_frontier = []
    for node in frontier:
        next_frontier.extend(graph.get(node, [])[:2])
    frontier = list(dict.fromkeys(next_frontier))
    print(depth + 1, frontier)
```

### Exercises — attempt before turning the page

1. Predict both printed frontiers. What changes when the per-node limit becomes three? What information does deduplication discard?

2. Five independent storage calls take 8, 12, 20, 9 and 11 ms. A preceding lookup takes 7 ms. Compare sequential and ideal parallel storage latency.

3. A query examines 1,000 edges in batches of 100. It finds enough matches in batch three. How many records can it avoid examining? When is stopping unsafe?

4. A service receives 4,000 requests/s with mean latency 40 ms. Estimate average in-flight requests. Why is that not the number of required threads?

5. A cache receives 20,000 node lookups/s with an 80% hit rate. Calculate misses. If hit rate drops to 50%, how much extra storage demand appears?

6. Design a query budget with a maximum depth, per-edge limit, total examined-edge limit and deadline. Explain how to signal truncation and distinguish missing optional metadata.



<!-- Original page 9 -->

## 8 | Answers and interview preparation

1. First frontier: P1, P2. Second: M1, M2, M4. With limit three: M1, M2, M3, M4. Deduplication loses the fact that M2 was reached through both profiles.

2. Sequential: 7 + 8 + 12 + 20 + 9 + 11 = 67 ms. Ideal parallel: 7 + 20 = 27 ms, excluding queueing and scheduling.

3. Avoid 700 records if later batches need not be read. Stopping is unsafe for an exact count, an unsorted top-k query or any query requiring all matches.

4. 4,000 × 0.040 = 160 in-flight requests on average. Async I/O can keep many requests pending without one thread per request.

5. Misses rise from 4,000/s to 10,000/s: 6,000 extra reads/s, or 2.5 times the original miss traffic.

6. Example: depth 3, 20 returned edges per node, 2,000 examined edges total, 100 ms deadline. Return explicit truncation metadata and separate enrichment status. Choose actual budgets from workload measurements.

### Three interview questions with explained answers

Why BFS for distributed traversal? It exposes independent lookups within a frontier for batching and concurrent I/O. The cost is frontier memory and possible fan-out explosion; bound both examined and returned work.

How do you avoid overwhelming a dependency? Use bounded concurrency, queue limits, deadlines and feedback from errors and latency. Isolate optional work and avoid retry amplification. Async alone is not admission control.

How do you decide what to cache? Consider reuse, volatility, size, retention and correctness requirements. Measure hit rates and stale responses. Use shorter TTLs or bypass cache for rapidly changing or correctness-critical data.

Primary source [1]: Netflix TechBlog, Part 3 (August 7, 2026). Read the original for its full examples and diagrams. This concludes the three-part RDG study sequence. ([link](https://netflixtechblog.com/how-and-why-netflix-built-a-real-time-distributed-graph-part-3-querying-the-graph-with-grpc-0f3468349607))


