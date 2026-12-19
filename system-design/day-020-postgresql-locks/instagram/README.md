# Tech with Krishna — Day 020: Lock contention

**Draft for review only. Fictional scenario.** Audience: students, junior engineers and interview candidates.

Learning outcome: Explain row-lock waiting, its impact on latency and connection capacity, and a safer short-transaction flow.

Framework: problem-agitate-solve, with Arjun as protagonist and Krishna as respectful visual mentor. Narrator explains the technical content; no invented Krishna dialogue or scripture.

## Five hooks

- Why is checkout stuck with healthy servers?
- One slow payment call delayed every buyer of a phone.
- Arjun added servers. The queue got worse.
- Why does a database query wait even when CPU is low?
- How does a two-second call slow the last item sale?

Selected: **Why is checkout stuck with healthy servers?**. It opens with a realistic incident that invites a bottleneck investigation.

## Carousel (9 slides)

Portrait 1080 × 1350. Midnight indigo, peacock teal, warm gold and ivory. Consistent miniature-inspired Arjun and Krishna artwork.

### Slide 1: Checkout is stuck

Copy: Arjun is assigned a festival sale. His API servers look healthy, but shoppers are still waiting.

Highlight: What is blocking them?

Layout / illustration: Shared original cover artwork: Arjun with laptop, Krishna as compassionate guide. 

### Slide 2: The first design

Copy: Arjun locks the stock row, then calls a remote payment API before committing.

Highlight: A transaction stays open

Layout / illustration: Native editable diagram, stacked nodes connected in order. Diagram labels, top to bottom: Begin + lock phone stock → Remote payment call → Commit.

### Slide 3: A slow call, a long queue

Copy: Payment takes two seconds in this example. Other buyers of that phone cannot acquire the same row lock.

Highlight: A hot row becomes a queue

Layout / illustration: Native editable diagram, stacked nodes connected in order. Diagram labels, top to bottom: Buyer A holds row → B waits | C waits → Connections stay occupied.

### Slide 4: Arjun seeks guidance

Copy: Why didn't adding API workers fix it? Krishna helps Arjun look at the shared resource holding everyone up.

Highlight: Find the actual bottleneck

Layout / illustration: Krishna artwork crop and narrator-led guidance, no invented quotation. 

### Slide 5: A single checkout counter

Copy: One clerk can use the stock ledger at a time. If each clerk holds it for 2 seconds, the ideal rate is only 0.5 updates/sec.

Highlight: Hold time limits throughput

Layout / illustration: Native editable diagram, stacked nodes connected in order. Diagram labels, top to bottom: One shared row → 2 seconds per holder → About 0.5 updates/sec.

### Slide 6: Shorter transactions

Copy: Reserve the item and commit. Contact payment using a stable request key. Finalize later in another short transaction.

Highlight: Move network I/O outside the lock

Layout / illustration: Native editable diagram, stacked nodes connected in order. Diagram labels, top to bottom: Reserve + commit → Payment with stable key → Finalize or release.

### Slide 7: Measure the queue

Copy: Arjun checks lock waits, blockers, transaction age and pool occupancy. CPU alone cannot explain the incident.

Highlight: Measure waiting resources

Layout / illustration: Native editable diagram, stacked nodes connected in order. Diagram labels, top to bottom: Blocked request → Blocking transaction → Long transaction age.

### Slide 8: A new trade-off

Copy: The revised design has a pending reservation. Arjun must handle expiration, payment failures and reconciliation.

Highlight: Correctness across steps

Layout / illustration: Arjun portrait and key learning, with gold emphasis. 

### Slide 9: Arjun asks you

Copy: If a hot row is locked for 100 ms per update, what is its ideal maximum serial throughput?

Highlight: Can more API workers help?

Layout / illustration: Arjun portrait and question; leave answer for the audience. 

## Reel

# Reel — Day 020

45–60 seconds. Conversational narrator voiceover; no invented speech for Krishna.

### 0–3s

Voiceover: Checkout is stuck, but the servers look healthy.

On-screen text: Why is it stuck?

Visual: Cover

### 3–12s

Voiceover: Arjun locks a stock row and calls a slow payment service inside the transaction.

On-screen text: Lock held

Visual: Three-step flow

### 12–23s

Voiceover: Other buyers wait. Pool slots fill. Adding workers can't speed up one locked row.

On-screen text: A holds, B and C wait

Visual: Queue diagram

### 23–37s

Voiceover: Krishna guides Arjun toward the shared resource. Reserve and commit first; call payment next; finalize in a short transaction.

On-screen text: Shorter lock duration

Visual: Mentor then revised flow

### 37–48s

Voiceover: Pending reservations now need expiry, failure handling and reconciliation.

On-screen text: Trade-off

Visual: Takeaway

### 48–57s

Voiceover: If a row is held 100 milliseconds at a time, how many serial updates per second can it handle?

On-screen text: Your prediction?

Visual: Question


## Story interactions

# Stories — Day 020

Poll: What do you inspect first if an UPDATE is waiting? CPU / Blocking transaction

Quiz: Which change directly reduces time the stock row is held? A) More API workers B) Move remote I/O outside a safe reservation transaction C) Longer timeout. Answer: B.

Prediction: 100ms hold time implies what ideal serial limit? Answer: 10 updates/sec, excluding overhead.

## Accuracy check

The scenarios are illustrative and not OpenAI incidents. No production metrics are invented. Diagram abstractions omit internal implementation details. Verify PostgreSQL behaviors against the lesson references: [study guide](../README.md).

Next episode: Deadlocks: two workers hold different resources and wait for one another.

## Downloads

- [Instagram_Carousel.pptx](Instagram_Carousel.pptx)
- [Instagram_Carousel.zip](Instagram_Carousel.zip)
- [Instagram_Drafts_Day_020.pdf](Instagram_Drafts_Day_020.pdf)
