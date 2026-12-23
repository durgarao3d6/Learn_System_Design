# Day 024 — OpenAI PostgreSQL: Backpressure, retry storms and load shedding
22 December 2026 | Beginner | 45–60 minutes including original reading and practice.

## Reading plan
Read [Scaling PostgreSQL to power 800 million ChatGPT users](https://openai.com/index/scaling-postgresql/) by Bohan Zhang, January 22, 2026. Today builds on Day 023 failover. Spend 10 minutes on foundations, 15 on worked examples, 15 on source checkpoints and 10–20 on practice.

## 1. Why a healthy database can become unavailable
Imagine an exam registration API. A browser sends a request, the API obtains a pooled connection, executes SQL and returns a result. CPU executes instructions, I/O moves data, and connections occupy finite resources. Throughput is completed work per second; latency is time per request; concurrency is the number of operations in flight. A queue holds work waiting for service. If arrivals exceed sustainable completions, waiting grows. A deadline bounds how long a caller is willing to wait, not necessarily how long the database executes.

## 2. Worked example: overload
All numbers are illustrative, not OpenAI metrics. Assume capacity 800 queries/s and 1,000 arrivals/s. With no rejection, the backlog grows by 200/s, or 1,000 after five seconds. Even if new arrivals stop, draining that backlog takes 1.25 seconds at constant capacity. Real capacity can fall during contention. A bigger queue buys time but cannot fix sustained overload.

Little's law relates average in-flight work L to throughput X and average time W in a stable system: L = X × W. At 600 completed requests/s and 0.1 s average latency, L = 60. At 0.5 s, L = 300 if throughput stays constant. This is not a steady-state formula for an indefinitely growing queue.

## 3. Retry feedback
Suppose 600 original queries/s and 40% retry once. Offered load becomes 840/s, above the illustrative 800/s capacity. A timeout can leave the original query running, so retries may overlap. A write timeout is ambiguous: the transaction may have committed. Use an idempotency key with a durable uniqueness constraint for eligible operations, and reconcile uncertain outcomes.

```mermaid
flowchart LR
 A[API] --> Q[Database queue]
 Q --> D[Database]
 D --> T[Slow response or timeout]
 T -->|Immediate retry| A
```

## 4. Backpressure and admission control
Backpressure communicates that a downstream component cannot accept work at the current pace. Admission control decides whether to accept new work. A rate limit caps starts over time; a concurrency limit caps simultaneous work. A token bucket permits bounded bursts: tokens replenish at a configured rate up to a maximum, and each admitted operation consumes tokens. A bounded queue rejects or delays excess work rather than accumulating unlimited waiting. Load shedding intentionally rejects selected work to preserve useful service.

Example: bucket capacity 100, refill 600/s, initially full. A burst of 150 requests at one instant admits 100 and rejects or defers 50. After 100 ms, 60 tokens replenish if none are consumed. This model limits starts, not active SQL; combine it with a concurrency cap and deadline.

```mermaid
flowchart LR
 U[Students] --> G[Admission gate]
 G -->|Admit| Q[Bounded queue]
 Q --> P[Connection pool]
 P --> D[Database]
 G -->|Reject| R[Clear overload response]
```

For HTTP APIs, 429 can communicate a rate limit and 503 temporary unavailability; Retry-After may guide eligible retries. Use exponential backoff with randomized jitter, a maximum attempt count and an overall deadline. For example, choose a random delay between zero and 200 ms, then zero and 400 ms, capped by remaining time. Retry only transient, safe operations. A shared retry budget prevents many clients from multiplying load. Avoid retries at every service layer: three attempts at each of three layers can produce 27 deepest-layer attempts.

## 5. Source walkthrough
Read these actual article headings in order using its contents navigation. The reported facts below are distinct from the fictional examples.

### Cracks in our initial design
OpenAI identifies overload feedback involving cache failures, costly SQL and sudden writes; retries worsened timeouts. [1] Draw the feedback loop in section 3. A cache outage is a change in downstream demand even if user traffic is unchanged.

### Scaling PostgreSQL to millions of QPS
The deployment retained one writer while moving suitable write-heavy workloads elsewhere. [1] Admission limits protect this bottleneck but cannot create unlimited write capacity.

### Reducing load on the primary
The team reduced unnecessary writes and controlled backfills. [1] Prefer eliminating work over rejecting useful requests.

### Query optimization
A 12-table join contributed to severe incidents. [1] A query consuming 20 CPU-ms costs twenty times a 1 CPU-ms query in a simplified model. Counting both equally misses the resource difference. Measure query fingerprints, execution time and CPU; avoid assuming all joins are bad.

### Single point of failure mitigation
Critical reads were separated from writer dependence. [1] During failover, capacity and routing may change; reduce admission rather than flooding the replacement.

### Workload isolation
Priority tiers and product separation limit interference. [1] Reserve capacity for registration writes; optional reports may wait. Isolation is stronger when resource pools are genuinely separate.

### Connection pooling
PgBouncer reduced connection overhead. [1] A pool is a concurrency boundary, but an unbounded waiting queue can still exhaust application memory. Measure wait time separately from SQL execution.

### Caching
Per-key cache-fill coordination reduces duplicate fetches. [1] Different missing keys still create load, so combine coalescing with admission limits.

### Scaling read replicas
Cascading WAL replication remained in testing. [1] Additional readers do not remove writer limits. During replica failure, reduce traffic rather than indiscriminately falling back to the writer.

### Rate limit
OpenAI deployed controls at application, pooler, proxy and query layers, including ORM-level throttling or blocking of query fingerprints. [1] This allows targeted shedding instead of rejecting all traffic. A fingerprint groups structurally similar SQL; avoid assuming it identifies identical execution cost. The article does not disclose thresholds, algorithms or retry budgets. Our token bucket and jitter examples are general design options, not claims about its implementation.

### Schema Management
Strictly controlled schema operations and throttled backfills reduce competing work. [1] A backfill should consume a separate budget and pause when production latency rises.

### Results and the road ahead
The article reports millions of queries/s and five-nines availability, with one highest-severity PostgreSQL incident in the preceding year during ImageGen growth. [1] These historical results do not establish the isolated effect of rate limiting. More write migration and replication work remained underway.

## 6. Recovery checklist
Observe queue age, in-flight requests, CPU, I/O, connection waits, timeout rate, retry amplification and successful business operations. Shed optional traffic first, lower concurrency when saturation persists, and restore capacity gradually after sustained improvement. Test a cache outage and a slow query in staging. Verify that rejection is bounded and critical requests still succeed. Do not use a single CPU threshold as proof of health.

# Exercises
## Questions
1. Capacity is 800 queries/s and arrivals are 1,000/s. How much backlog accumulates in five seconds?
2. 600 requests/s each make one query; 40% retry once. What is offered load?
3. A query costs 20 CPU-ms and another costs 1 CPU-ms. Why is a uniform request limit insufficient?
4. What happens if a timeout does not cancel database work?
## Answers
1. 1,000 queries, assuming no rejection or abandonment and constant service.
2. 840 queries/s. A system sized for 800/s is overloaded.
3. Equal counts can consume twentyfold different CPU budgets; use cost-aware limits and separate expensive query classes.
4. The original may continue while a retry starts, increasing concurrency. Propagate cancellation where supported and bound retries; cancellation is not proof a write did not commit.

# Interview questions
1. **Rate limit or concurrency limit?** Rate limits control starts per interval; concurrency limits cap work in flight. Use both because slower service increases in-flight work at a fixed arrival rate.
2. **Why jitter?** Exponential backoff increases delay after repeated failures; random jitter spreads retries across time. Neither replaces a retry budget or deadline.
3. **How do you protect critical traffic?** Separate priority capacity, reject optional work early, limit expensive query classes, monitor saturation and recover gradually. Avoid bypass paths that defeat the budget.

# References
- [OpenAI: Scaling PostgreSQL to power 800 million ChatGPT users](https://openai.com/index/scaling-postgresql/), Bohan Zhang, January 22, 2026.
- [Google SRE: Addressing cascading failures](https://sre.google/sre-book/addressing-cascading-failures/) (optional further reading).
- [AWS Builders Library: Timeouts, retries and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/) (optional further reading).

Next: schema changes, locks and safe backfills.

## Tech with Krishna drafts
# Tech with Krishna
Fictional scenario; review only. Audience: freshers and interview candidates. Outcome: explain overload feedback and admission control. Framework: problem, agitation, solution.
Five hooks: Can retries crash an app? Why does trying again slow everyone down? What happens when a queue never empties? Can a timeout create more work? Why would an API reject a student?
Selected: Can retries crash an app? It reveals a counterintuitive consequence.
Portrait 1080 × 1350; midnight indigo #101638, peacock teal #45D6C2, warm gold #FFD16B, ivory #FFF8E8. Gold headlines, ivory copy, teal diagram nodes; feather motif, slide number and swipe cue. Original miniature-inspired cover; Arjun in mustard kurta, Krishna with peacock feather and flute. Narrator-led, no invented Krishna speech.
## Slide 1: Can retries crash an app?
Copy: Arjun must keep exam registration online. Why not retry every failed request?
Highlight: Can retries crash an app?
Layout/illustration: Cover: Arjun at laptop, Krishna beside him with flute and feather. Use editable nodes and arrows where specified.

## Slide 2: The first design
Copy: Every timeout triggers an immediate retry.
Highlight: The first design
Layout/illustration: Student → API → DB; timeout → API retry. Use editable nodes and arrows where specified.

## Slide 3: Students keep waiting
Copy: The database slows. Retries add even more work.
Highlight: Students keep waiting
Layout/illustration: 600 original + 240 retries = 840 queries/s; capacity 800. Use editable nodes and arrows where specified.

## Slide 4: Arjun is puzzled
Copy: Why is trying harder making things worse? Krishna guides him to trace the queue.
Highlight: Arjun is puzzled
Layout/illustration: Mentor and learner beside growing queue. Use editable nodes and arrows where specified.

## Slide 5: A crowded counter
Copy: A clerk can serve only so many students. Sending the same student back into line adds work.
Highlight: A crowded counter
Layout/illustration: Queue → clerk; repeated ticket loops to queue. Use editable nodes and arrows where specified.

## Slide 6: Control the entrance
Copy: Arjun adds a rate limit and a bounded queue. Excess work gets a clear response.
Highlight: Control the entrance
Layout/illustration: API → admission gate → bounded queue → DB; gate → reject. Use editable nodes and arrows where specified.

## Slide 7: Retry with care
Copy: Use a deadline, limited attempts and randomized backoff. Do not retry every error.
Highlight: Retry with care
Layout/illustration: Timeout → budget check → wait with jitter → retry or stop. Use editable nodes and arrows where specified.

## Slide 8: Arjun revises the design
Copy: Protect exam submissions first. Delay optional reports. Measure recovery before raising limits.
Highlight: Arjun revises the design
Layout/illustration: Critical → reserved capacity; optional → limited capacity. Use editable nodes and arrows where specified.

## Slide 9: Arjun asks you
Copy: If database latency doubles, would a fixed request rate still be safe?
Highlight: Arjun asks you
Layout/illustration: Arjun with question; no answer on slide. Use editable nodes and arrows where specified.

# Reel (55 seconds)
0–3s: Can retries crash an app? | Hook | Arjun at laptop.
3–13s: Arjun builds exam registration. Every timeout causes another attempt. | Immediate retry | API to database loop.
13–24s: In our fictional example, 600 requests plus 240 retries exceed capacity of 800. Students wait longer. | 840 > 800 | Queue grows.
24–35s: With Krishna as his visual mentor, Arjun studies a crowded counter. Rejoining the queue adds work. | Backpressure | Clerk analogy.
35–47s: He limits admissions, reserves critical capacity and retries only within a deadline, with jitter. | Limit, wait, stop | Gate diagram.
47–55s: Arjun asks: if latency doubles, is the same request rate safe? | Your decision? | Arjun.

# Stories
Poll: Retry every timeout? Yes / Only within a budget.
Quiz: Which caps in-flight work? A rate limit / A concurrency limit. Answer: concurrency limit.
Prediction: Capacity 800/s, demand 840/s. Answer: backlog grows by 40/s without shedding.

Accuracy: numerical examples are fictional; rate limiting and concurrency control differ. A timeout is not proof of rollback. Next episode: safe schema changes and backfills.

## Downloadable files (Day 024)

- [Study PDF](Day_024_OpenAI_PostgreSQL_Backpressure.pdf) — complete archived study lesson, diagrams, exercises and answers.
- [Instagram drafts PDF](instagram/Instagram_Drafts_Day_024.pdf) — review copy, reel and Stories.
- [Editable Instagram carousel PPTX](instagram/Instagram_Carousel.pptx) — nine portrait slides for Canva import.
- [Instagram carousel PNG ZIP](instagram/Instagram_Carousel.zip) — nine matching 1080 × 1350 images.

Generated on 2026-12-23 from the archived Day 024 Markdown. The carousel uses the recurring original Arjun–Krishna series art; all scenarios and rates are illustrative. Drafts only; no social publication.
