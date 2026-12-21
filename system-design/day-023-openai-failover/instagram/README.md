# Tech with Krishna — Day 023: Failover and fencing

**Draft for review only. Fictional scenario.** Audience: students, junior engineers and interview candidates.

Learning outcome: Explain why failover requires fencing and how a single writer regains authority safely.

Framework: problem-agitate-solve, with Arjun as protagonist and Krishna as respectful visual mentor. Narrator explains the technical content; no invented Krishna dialogue or scripture.

## Five hooks

- Two databases. One exam seat. Both sold?
- Why did failover make a booking incorrect?
- Can an unreachable database still accept writes?
- Arjun promoted a standby. What went wrong?
- How can a backup become a second primary?

Selected: **Two databases. One exam seat. Both sold?**. It shows the business consequence of split-brain before naming it.

## Carousel (9 slides)

Portrait 1080 × 1350. Midnight indigo, peacock teal, warm gold and ivory. Consistent miniature-inspired Arjun and Krishna artwork.

### Slide 1: One seat. Two bookings?

Copy: Arjun is assigned exam registration reliability. What happens if his only database writer goes offline?

Highlight: Can he keep bookings correct?

Layout / illustration: Shared original cover artwork: Arjun with laptop, Krishna as compassionate guide. 

### Slide 2: Arjun's first design

Copy: If the primary stops replying to a heartbeat, he immediately promotes its standby.

Highlight: A timeout triggers promotion

Layout / illustration: Native editable diagram, stacked nodes connected in order. Diagram labels, top to bottom: Primary A stops replying → Monitor detects timeout → Standby B promoted.

### Slide 3: A costly surprise

Copy: A network fault hides A from the monitor. A still serves student 1. B serves student 2. Both sell the last seat.

Highlight: Split-brain

Layout / illustration: Native editable diagram, stacked nodes connected in order. Diagram labels, top to bottom: Student 1 | Student 2 → Old A: writer | New B: writer → Two conflicting bookings.

### Slide 4: Arjun is confused

Copy: How can a database be unreachable and still write? Krishna guides him to distinguish reachability from authority.

Highlight: A timeout is not proof.

Layout / illustration: Krishna artwork crop and narrator-led guidance, no invented quotation. 

### Slide 5: One authorised clerk

Copy: Imagine an exam counter. The replacement clerk must receive sole authority to issue seats. The old clerk cannot issue more.

Highlight: Fencing prevents stale authority.

Layout / illustration: Native editable diagram, stacked nodes connected in order. Diagram labels, top to bottom: Old clerk's authority revoked → Replacement authorised → One authoritative seat register.

### Slide 6: Arjun redesigns failover

Copy: Establish authority, enforce fencing on A, then promote B and route new writes to it.

Highlight: One authoritative writer

Layout / illustration: Native editable diagram, stacked nodes connected in order. Diagram labels, top to bottom: Establish authority → Fence old primary A → Promote B; route writes.

### Slide 7: The recovery trade-off

Copy: If safe authority is uncertain, Arjun temporarily refuses writes. An async replica may lack recent commits.

Highlight: Availability vs. durability

Layout / illustration: Native editable diagram, stacked nodes connected in order. Diagram labels, top to bottom: Safe promotion? → Yes: resume writes | No: pause writes.

### Slide 8: What Arjun learned

Copy: Failover restores a service by transferring authority. Check the timeline, reconnect clients and rebuild redundancy.

Highlight: Protect the single-writer rule.

Layout / illustration: Arjun portrait and key learning, with gold emphasis. 

### Slide 9: Arjun asks you

Copy: The old primary comes back online. Would you let it accept writes again before checking its history?

Highlight: What would you fence?

Layout / illustration: Arjun portrait and question; leave answer for the audience. 

## Reel

# Reel — Day 023

45–60 seconds. Conversational narrator voiceover; no invented speech for Krishna.

### 0–3s

Voiceover: One exam seat. How did two students book it?

On-screen text: One seat, two bookings

Visual: Cover

### 3–14s

Voiceover: Arjun promotes the standby whenever the primary misses a heartbeat.

On-screen text: Promote on timeout

Visual: Initial flow

### 14–25s

Voiceover: A network partition hides the old primary, but it keeps writing. Now both servers sell the seat.

On-screen text: Split-brain

Visual: Two lanes

### 25–38s

Voiceover: With Krishna as his mentor, Arjun learns that fencing removes the old writer's authority before the replacement takes over.

On-screen text: Fencing

Visual: Clerk analogy

### 38–49s

Voiceover: He verifies authority, fences A, promotes B, reconnects clients, and restores redundancy.

On-screen text: Safe failover

Visual: Three-step flow

### 49–58s

Voiceover: What should happen when the old primary returns?

On-screen text: Should A write again?

Visual: Arjun


## Story interactions

# Stories — Day 023

Poll: Does a failed heartbeat prove the primary is dead? Yes / No

Quiz: What prevents a stale writer accepting authoritative updates? A) More replicas B) Fencing C) Longer cache TTL. Answer: B.

Prediction: B is promoted but A returns with divergent history. Answer: keep A fenced, reconcile and rewind or rebuild as a standby.

## Accuracy check

The scenarios are illustrative and not OpenAI incidents. No production metrics are invented. Diagram abstractions omit internal implementation details. Verify PostgreSQL behaviors against the lesson references: [study guide](../README.md).

Next episode: Failure detection, backpressure and retry storms.
