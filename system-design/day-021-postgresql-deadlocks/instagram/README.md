# Tech with Krishna — Day 021: Deadlocks

**Draft for review only. Fictional scenario.** Audience: students, junior engineers and interview candidates.

Learning outcome: Explain a circular wait, PostgreSQL deadlock recovery, consistent lock ordering and bounded retry.

Framework: problem-agitate-solve, with Arjun as protagonist and Krishna as respectful visual mentor. Narrator explains the technical content; no invented Krishna dialogue or scripture.

## Five hooks

- Two transfers. Neither can finish.
- A waits for B. B waits for A. Now what?
- Arjun's database is waiting on itself.
- Why did one perfectly valid transfer fail?
- How can two transactions block each other forever?

Selected: **Two transfers. Neither can finish.**. The conflict is immediately visual and the mystery leads naturally to a wait-for graph.

## Carousel (9 slides)

Portrait 1080 × 1350. Midnight indigo, peacock teal, warm gold and ivory. Consistent miniature-inspired Arjun and Krishna artwork.

### Slide 1: Two transfers. Neither finishes.

Copy: Arjun's new assignment: design money transfers. One customer sends A to B while another sends B to A.

Highlight: Fictional concurrent transfers

Layout / illustration: Shared original cover artwork: Arjun with laptop, Krishna as compassionate guide. 

### Slide 2: The naive transfer

Copy: Each transaction locks its sender first, then its receiver. That seems natural to Arjun.

Highlight: Opposite lock order

Layout / illustration: Native editable diagram, stacked nodes connected in order. Diagram labels, top to bottom: T1 locks A | T2 locks B → T1 wants B | T2 wants A.

### Slide 3: A circular wait

Copy: T1 holds A and waits for B. T2 holds B and waits for A. Neither can finish normally.

Highlight: Deadlock

Layout / illustration: Two editable transaction boxes, opposing arrows labelled waits for B and waits for A. 

### Slide 4: Arjun seeks guidance

Copy: He asks why waiting longer cannot solve this. Krishna helps him examine the dependency between the two transactions.

Highlight: Trace who waits for whom

Layout / illustration: Krishna artwork crop and narrator-led guidance, no invented quotation. 

### Slide 5: The narrow passage

Copy: Two people cannot pass because each needs the other to move. One must step back. A database can abort one transaction.

Highlight: Break the cycle

Layout / illustration: Native editable diagram, stacked nodes connected in order. Diagram labels, top to bottom: T2 rolls back → B unlocks → T1 can finish.

### Slide 6: The database recovers

Copy: PostgreSQL detects a deadlock, aborts a participating transaction and releases its locks. The victim can retry safely.

Highlight: SQLSTATE 40P01

Layout / illustration: Native editable diagram, stacked nodes connected in order. Diagram labels, top to bottom: Detect cycle → Abort one transaction → Survivor continues.

### Slide 7: Arjun changes the order

Copy: Every transfer locks A first, then B, regardless of sender. One waits for A while the other can finish.

Highlight: Consistent resource ordering

Layout / illustration: Native editable diagram, stacked nodes connected in order. Diagram labels, top to bottom: T1 + T2 request A first → Lock A, then B → Apply transfer and commit.

### Slide 8: A safe retry strategy

Copy: Retry the entire aborted transaction with a limit and jitter. Use a stable request key; a lost commit response is different.

Highlight: Bound retries

Layout / illustration: Arjun portrait and key learning, with gold emphasis. 

### Slide 9: Arjun asks you

Copy: T1 waits for T2, T2 waits for T3, and T3 waits for T1. Is it ordinary waiting or a deadlock?

Highlight: Find the cycle

Layout / illustration: Arjun portrait and question; leave answer for the audience. 

## Reel

# Reel — Day 021

45–60 seconds. Conversational narrator voiceover; no invented speech for Krishna.

### 0–3s

Voiceover: Two transfers. Neither can finish. Why?

On-screen text: Two transactions stuck

Visual: Cover

### 3–12s

Voiceover: Arjun locks each sender first. T1 gets A, T2 gets B.

On-screen text: T1 holds A; T2 holds B

Visual: Opposite order

### 12–23s

Voiceover: T1 wants B. T2 wants A. Krishna helps Arjun trace the dependency: it's a cycle.

On-screen text: Deadlock

Visual: Mentor then wait-for graph

### 23–35s

Voiceover: PostgreSQL breaks the cycle by aborting a participant and releasing its locks.

On-screen text: Rollback victim

Visual: Recovery flow

### 35–48s

Voiceover: Arjun changes both paths to lock A before B. One waits; the other can finish. Safe retries have limits.

On-screen text: Consistent ordering

Visual: Revised flow

### 48–57s

Voiceover: If three transactions form a circular wait, what would you call it?

On-screen text: Can you spot the cycle?

Visual: Audience question


## Story interactions

# Stories — Day 021

Poll: Can increasing the timeout alone fix a deadlock? Yes / No

Quiz: Which prevents the shown two-row deadlock? A) Always lock sender first B) Always lock accounts in ascending ID order C) Add replicas. Answer: B, for all participants following the order.

Prediction: If T2 aborts before committing, does its debit persist? Answer: no, the transaction is rolled back.

## Accuracy check

The scenarios are illustrative and not OpenAI incidents. No production metrics are invented. Diagram abstractions omit internal implementation details. Verify PostgreSQL behaviors against the lesson references: [study guide](../README.md).

Next episode: Idempotency and distributed workflows: what if commit succeeded but the response was lost?

## Downloads

- [Instagram_Carousel.pptx](Instagram_Carousel.pptx)
- [Instagram_Carousel.zip](Instagram_Carousel.zip)
- [Instagram_Drafts_Day_021.pdf](Instagram_Drafts_Day_021.pdf)
