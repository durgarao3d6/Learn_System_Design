# Day 008 — Original study guide

> Archived from the original lesson attachment (13 pages). Prose, examples and exercises are transcribed from that attachment; formatting and page-based navigation are adapted to Markdown. Diagrams are cropped directly from the original pages, not regenerated. [Primary engineering article](https://stripe.com/blog/idempotency).

<!-- Original page 1 -->

## DAY 008 | STRIPE

### Reliable APIs: idempotency, retries and ambiguous failures

System Design Masterclass • 6 December 2026 • Beginner to intermediate

Core reading: Designing robust and predictable APIs with idempotency — Brandur Leach, February 22, 2017 [1]. ([link](https://stripe.com/blog/idempotency))

Today we rotate from GitHub storage coordination to payment API correctness. This older article is deliberately selected because its failure model is fundamental to distributed systems. The article is a design explanation, not an incident postmortem or performance benchmark.

### Study plan | 60 minutes

Read fundamentals (15 min), study the article and analysis (20 min), implement the lab (15 min), then attempt the questions (10 min).

### Contents

02 — Product context and request lifecycle

03 — State, HTTP and idempotency

04 — Transactions and concurrency

05 — Planning for failure

06 — Making liberal use of idempotency

07 — Guaranteeing exactly-once semantics

08 — Being a good distributed citizen

09 — Codifying the design of robust APIs

10 — Production design extension

11 — Practical lab

12 — Exercises and interview questions

13 — Answers and references



<!-- Original page 2 -->

## 1 | Product context and request lifecycle

Imagine a shop selling a book for 500 rupees. Its backend asks a payment provider to collect the amount. The provider is a separate system: the shop cannot directly inspect its memory or database. An application programming interface (API) is the contract by which the shop asks the provider to act.

![Original page 2, figure 1](diagrams/figure-01.png)

**Figure text:** Shop backend Payment API Durable state

A request carries a method, a target, headers and often a body. A response carries a status and usually a body. HTTP (Hypertext Transfer Protocol) defines the communication semantics. A timeout is a local decision to stop waiting; it does not cancel a remote transaction automatically.

### Two different kinds of success

Business success means the payment was recorded. Communication success means the shop received and understood the response. The two are not atomic: the network can fail between them. If a shop marks an order unpaid whenever a response is missing, it can contradict the payment provider.

### Worked example

At time 0 the shop sends a request. At 80 ms the provider commits a payment. At 100 ms the response is lost. At 2 seconds the shop times out. The payment exists even though the shop has no confirmation. These numbers are invented for learning.

Recall Day 1: a database commit is a local durability event, not a promise that every other machine knows about it. Today we build on that distinction.



<!-- Original page 3 -->

## 2 | State, HTTP and idempotency

An operation changes a system from one state to another. An idempotent operation has the same intended effect when repeated as when performed once. If f is the operation and x the state, f(f(x)) = f(x). This is about effect, not necessarily identical response bytes.

### Set versus increment

```
balance = 100
set_balance(150)  # 150
set_balance(150)  # still 150
```

```
count = 0
increment()       # 1
increment()       # 2
```

Setting a value to a fixed target is naturally repeatable. Incrementing a counter is not. In a payment service, creating two charges of the same amount may be intentional, so the amount alone cannot identify a duplicate.

### HTTP methods

GET retrieves a representation; PUT replaces or creates a resource at a known target; DELETE removes the target association. PUT and DELETE have idempotent intended semantics. A repeated DELETE can return a different status after the resource is gone. POST often creates a new resource and needs an application-level mechanism for safe retries. PATCH is not necessarily idempotent.

A request identifier for tracing may change on every attempt. An idempotency key identifies the logical operation and stays unchanged across retries. Do not confuse the two.



<!-- Original page 4 -->

## 3 | Transactions and concurrency

A transaction groups database operations into one unit. ACID stands for atomicity, consistency, isolation and durability. Atomicity means all changes commit or none do; isolation governs interactions with concurrent transactions. A unique constraint prevents two rows from claiming the same identity.

### The check-then-act race

![Original page 4, figure 2](diagrams/figure-02.png)

**Figure text:** Worker A checks Worker B checks Both execute

Both workers may observe that a key is missing before either inserts it. A normal read followed by an unprotected write is therefore insufficient. Use a unique constraint or an atomic conditional insert, then ensure the business effect and result are committed together when they share a database.

### Why a remote call changes the problem

A local database transaction cannot roll back a payment that a separate provider has already accepted. If the process dies after the provider accepts the charge but before the local commit, the next worker must reconcile the uncertain outcome. A stable downstream key or a provider operation lookup is essential.

A transactional outbox is a table of pending messages written in the same transaction as business state. A worker sends them later. This prevents losing the intent between committing and sending, but delivery can repeat, so the receiver still needs deduplication. This is a general design extension, not a claim about Stripe internals.



<!-- Original page 5 -->

## 4 | Planning for failure

Reading checkpoint: Planning for failure [1]. If the browser does not jump, locate the heading manually. ([link](https://stripe.com/blog/idempotency#:~:text=Planning%20for%20failure))

Article finding [1]: Leach distinguishes failure before connection, interruption during execution, and loss of the reply after completion.

### Analyze the three cases

Before delivery: if we truly know the request never reached the service, no remote effect exists. But many client errors cannot prove this. During execution: the server might have rolled back, committed, or left a recoverable workflow. After execution: the effect exists and only the evidence is missing.

![Original page 5, figure 3](diagrams/figure-03.png)

**Figure text:** Request sent Commit succeeds Reply lost

A client that sees only a timeout cannot reliably distinguish these cases. This is an information problem, not merely a slow-network problem. Increasing the timeout may reduce false alarms, but cannot eliminate ambiguity.

### Before and after (conceptual)

Naive client: timeout -> create a new payment. Reliable client: timeout -> repeat the same logical operation identifier. The second approach shifts responsibility for deciding whether to execute, resume or replay to the system that can inspect durable state.

The article does not identify a named production outage, its date, or a measured failure rate. We should not manufacture those details.



<!-- Original page 6 -->

## 5 | Making liberal use of idempotency

Reading checkpoint: Making liberal use of idempotency [1]. If the browser does not jump, locate the heading manually. ([link](https://stripe.com/blog/idempotency#:~:text=Making%20liberal%20use%20of%20idempotency))

Article finding [1]: The article uses a DNS record PUT to illustrate a naturally repeatable operation, contrasting it with actions that create additional effects.

### Translate the example

DNS (Domain Name System) maps names to information such as network addresses. Imagine setting a record for files.example.com to storage.example.com. A repeated request specifies the same target and desired value. It need not create another independent record.

```
PUT /records/files.example.com
{"type":"CNAME", "value":"storage.example.com"}
```

A CNAME record points one domain name to another. If the server implements replacement correctly, the second identical request leaves the intended record unchanged. Logging each attempt is still possible.

### Limits of natural idempotency

Suppose a different administrator changes the record between the two attempts. Retrying the original PUT may overwrite the newer change. Idempotency does not guarantee protection against intervening operations. A version check or conditional request can prevent lost updates. This connects to GitHub compare-and-swap from Day 7.

Design choice: prefer a resource with a stable identifier and a desired state where that fits the domain. For independent purchases, however, two identical payloads may represent different legitimate intentions. We need explicit operation identity.



<!-- Original page 7 -->

## 6 | Guaranteeing exactly-once semantics

Reading checkpoint: Guaranteeing [1]. If the browser does not jump, locate the heading manually. ([link](https://stripe.com/blog/idempotency#:~:text=Guaranteeing))

Article finding [1]: Stripe described accepting client-generated Idempotency-Key headers on POST mutations, with retries able to execute, recover or replay according to prior progress.

![Original page 7, figure 4](diagrams/figure-04.png)

**Figure text:** POST key K Lookup key K Execute or replay

### Worked example: order 42

```
POST /payments
Idempotency-Key: order42-attempt1
{"amount":50000,"currency":"inr"}
```

The amount is expressed in minor units in this teaching example. The first call creates payment P1; the response disappears. The second call uses the same key and parameters. A replay returns the stored result instead of creating P2. A genuinely new purchase gets a new key.

### Read the current contract separately [2]

Stripe API v1 retains the first executed response status and body, even a 500. Keys can be pruned once at least 24 hours old; reuse after pruning can initiate new work. Parameter mismatches are rejected. Validation failures and conflicts before execution are not recorded as completed results. API v2 has different recovery semantics, including possible completion of failed work.

Exactly-once effect is conditional on the contract, key lifetime and correct implementation. It is not exactly-once network delivery, nor a guarantee that a payment eventually succeeds. Do not create a fresh key just because a response is uncertain.



<!-- Original page 8 -->

## 7 | Being a good distributed citizen

Reading checkpoint: Being a good distributed citizen [1]. If the browser does not jump, locate the heading manually. ([link](https://stripe.com/blog/idempotency#:~:text=Being%20a%20good%20distributed%20citizen))

Article finding [1]: The author recommends exponential backoff with random jitter and describes the Stripe Ruby library using those techniques alongside idempotency keys.

### Why retry safety is not enough

Even a duplicate request requires network, authentication and lookup work. If 1,000 clients each make three additional attempts, the service may receive 4,000 attempts for only 1,000 logical operations. The system can be correct but unavailable.

### Static worked simulation

Let the initial delay be 200 ms and cap the delay at 2 seconds. The first five delay ceilings are 200, 400, 800, 1,600 and 2,000 ms. With full jitter, choose a random delay between zero and each ceiling. The expected cumulative waiting time is 2,500 ms, excluding request execution.

```
delay = random.uniform(0, min(2, 0.2 * 2**n))
```

Without jitter, clients that fail together may retry together. With jitter, their requests spread across time. For example, if 1,000 clients uniformly choose a delay within one second, about 100 are expected in any 100 ms interval. This is an expectation, not a guarantee.

Add a total deadline, attempt limit, and retryable-error classification. Respect server retry guidance when available. Do not retry permanent validation failures indefinitely. These are general engineering safeguards, not reported Stripe configuration values.



<!-- Original page 9 -->

## 8 | Codifying the design of robust APIs

Reading checkpoint: Codifying the design of robust APIs [1]. If the browser does not jump, locate the heading manually. ([link](https://stripe.com/blog/idempotency#:~:text=Codifying%20the%20design%20of%20robust%20APIs))

Article finding [1]: The conclusion combines consistent recovery, safe repeated operations and considerate retry behavior.

### Turn principles into invariants

An invariant is a property that must remain true. For a payment operation, one key must never authorize two independent business effects within the supported contract. A second invariant is that a successful response must refer to an actual committed result. A third is that recovery should not create unbounded traffic.

Client and server have different jobs. The client persists the operation identity before sending, repeats it only for the same intent, and stops or reconciles when the retry budget expires. The server authenticates, validates, coordinates concurrent attempts and retains enough durable information to respond safely.

### Article coverage checklist

Introduction: network uncertainty. Planning for failure: three failure windows. Making liberal use of idempotency: naturally repeatable methods. Guaranteeing exactly-once semantics: operation keys. Being a good distributed citizen: backoff and jitter. Codifying the design of robust APIs: combined principles. All substantive headings covered.

The 2017 article reports an API capability and a library behavior, not a migration benchmark. It does not disclose the backing database, replication topology, lock implementation, or future rollout schedule. The current documentation [2] supplements the historical article; it is not evidence that every modern behavior existed in 2017.



<!-- Original page 10 -->

## 9 | Production design extension

The following architecture is a proposed teaching design, not Stripe's disclosed implementation. It combines our earlier PostgreSQL, cache and coordination lessons.

![Original page 10, figure 5](diagrams/figure-05.png)

**Figure text:** Authenticated API Operation table Payment worker

### Durable operation state

Store a tenant ID, operation key, canonical request fingerprint, status, provider reference and result. A composite unique constraint on tenant and key prevents cross-tenant collisions. Authenticate before looking up results. Never store raw card data or sensitive identifiers in keys.

A new request atomically claims the key and records intent. A matching completed request returns the saved result. A matching in-progress request can return a pending response or wait within a deadline. A mismatched fingerprint is rejected. A worker uses a stable downstream key and reconciles uncertain provider results before changing status.

### Capacity estimate

At 200 new operations per second and a 24-hour retention period, the store holds 17.28 million records. At an assumed 500 bytes each, raw data is 8.64 GB (decimal), excluding indexes, replicas and storage overhead. Doubling retention doubles steady-state record count. These are illustrative inputs.

Monitor duplicate suppression, key conflicts, unresolved operations, retry attempts per logical operation and age of pending work. Avoid logging payment secrets. An expired local record must not silently allow an old order to be charged again; business-level order identity and reconciliation can provide longer-lived protection.



<!-- Original page 11 -->

## 10 | Practical lab: SQLite

Run this Python 3 example locally. It models a payment as a database row, not a real financial transaction. SQLite is included with Python. The unique key and effect are in one database transaction.

```
import sqlite3
```

```
db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE payments ("
           "k TEXT PRIMARY KEY, amount INTEGER)")
```

```
def pay(k, amount):
    with db:
        db.execute("INSERT INTO payments VALUES (?, ?) "
                   "ON CONFLICT(k) DO NOTHING", (k, amount))
        saved = db.execute("SELECT amount FROM payments "
                           "WHERE k=?", (k,)).fetchone()[0]
        if saved != amount:
            raise ValueError("key reused with different amount")
        return {"payment": k, "amount": saved}
```

```
pay("order-42", 50000)  # pretend response was lost
print(pay("order-42", 50000))
print(db.execute("SELECT COUNT(*) FROM payments").fetchone())
```

Expected count: (1,). Try calling pay with the same key and amount 60000: it raises ValueError. Try a different key with the original amount: the count becomes two.

Limitations: in-memory data disappears on restart; this single-connection example does not test multi-process contention, authentication, remote side effects, or response serialization. Replace the database path with a local file to experiment with persistence. Do not use this as a real payment integration.



<!-- Original page 12 -->

## 11 | Exercises and interview questions

### Knowledge checks

1. A server commits an operation but the client times out. What can the client conclude about the operation?

2. Is setting a profile name to a fixed value idempotent? Is adding 10 to a balance idempotent? Explain.

3. Why is a unique constraint stronger than checking for an existing key before inserting?

4. A request uses a key that has expired from the provider store. Is it always safe to repeat?

5. At 50 new operations per second and 48-hour retention, how many records are retained at steady state?

### Lab challenges

A. Add currency to the lab and reject reuse with different currency. B. Add a second table representing order state and update it in the same transaction. C. Explain why replacing that second table with a remote HTTP call changes the failure model.

### Interview practice

I. Design a payment endpoint that can safely handle duplicate requests from multiple application servers. Draw the state transitions and explain the commit boundary.

II. How would you handle a payment provider timeout if your local database transaction cannot roll back the provider operation?

III. A downstream service is overloaded and clients are retrying. How would you reduce amplification while preserving recovery?

Spend ten minutes answering without looking at the next page.



<!-- Original page 13 -->

## 12 | Answers and references

1. The outcome is unknown from the timeout alone. 2. Setting a fixed name is idempotent in intended effect; adding 10 repeatedly changes the balance. 3. A unique constraint arbitrates competing inserts atomically; an unprotected preliminary read does not. 4. No. Reconcile using durable business identity and provider state. 5. 50 x 48 x 3,600 = 8,640,000 records.

Lab A: persist currency and compare it along with amount. B: write both rows inside the same transaction and roll back on error. C: the remote service has an independent commit boundary; use a stable downstream key, durable intent and reconciliation.

### Interview answers

I. Authenticate, scope the key by tenant, validate a canonical fingerprint, claim it atomically, and commit the local effect and result together. Replay matching completed requests; reject mismatches and handle in-progress requests explicitly. For external effects, use a recoverable workflow.

II. Persist the intent before calling the provider. On timeout, retain the same downstream key, query or retry according to the provider contract, and reconcile the local order. Do not blindly issue a new payment. Escalate unresolved outcomes after the deadline.

III. Retry only eligible failures with bounded exponential backoff and jitter, respect server guidance, limit concurrency and use a retry budget. Track attempts per operation and use load shedding where appropriate. Idempotency prevents duplicate effects but does not eliminate resource consumption.

### References and optional reading

[1] Brandur Leach, Stripe, February 22, 2017. Original engineering article. Read in full for the historical design rationale. ([link](https://stripe.com/blog/idempotency))

[2] Stripe API reference, Idempotent requests, accessed December 6, 2026. ([link](https://docs.stripe.com/api/idempotent_requests))

[3] RFC 9110, section 9.2.2 (optional HTTP semantics reading). ([link](https://www.rfc-editor.org/rfc/rfc9110.html#section-9.2.2))

Takeaway: identify the business operation independently of network attempts, preserve its durable outcome, and bound the cost of recovery.


