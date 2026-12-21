# Tech with Krishna — Day 022: WAL and cascading replication

**Draft for review only. Fictional scenario.** Audience: students, junior engineers and interview candidates.

Learning outcome: Explain WAL replication, stale reads and why cascading replication redistributes primary load.

Framework: problem-agitate-solve, with Arjun as protagonist and Krishna as respectful visual mentor. Narrator explains the technical content; no invented Krishna dialogue or scripture.

## Five hooks

- Why does adding readers slow the writer?
- Arjun added replicas. Why did replication lag grow?
- Can a database copy overwhelm the original?
- Why does a student see yesterday’s progress?
- What if 50 replicas all ask one writer for changes?

Selected: **Why does adding readers slow the writer?**. A practical paradox opens the story and introduces fan-out.

## Carousel (9 slides)

Portrait 1080 × 1350. Midnight indigo, peacock teal, warm gold and ivory. Consistent miniature-inspired Arjun and Krishna artwork.

### Slide 1: More readers. Slower writer?

Copy: Arjun is assigned a learning app. Students read progress all day. Can he add unlimited replicas?

Highlight: Why does the writer struggle?

Layout / illustration: Shared original cover artwork: Arjun with laptop, Krishna as compassionate guide. 

### Slide 2: Arjun's first architecture

Copy: Every read replica receives its own copy of WAL from the primary. Reads spread out, but WAL still starts at one writer.

Highlight: Direct fan-out

Layout / illustration: Native editable diagram, stacked nodes connected in order. Diagram labels, top to bottom: Primary: WAL → Replica A | Replica B → Eligible reads | Eligible reads.

### Slide 3: The hidden cost

Copy: Imagine 20 MB/s of WAL and 50 independent streams. The writer sends 1,000 MB/s before overhead.

Highlight: Illustrative: 20 × 50 = 1,000 MB/s

Layout / illustration: Native editable diagram, stacked nodes connected in order. Diagram labels, top to bottom: 20 MB/s WAL → 50 direct streams → 1,000 MB/s outgoing payload.

### Slide 4: Arjun asks why

Copy: More copies helped readers. Why is the primary overloaded? Krishna guides him to trace each stream.

Highlight: Follow the data

Layout / illustration: Krishna artwork crop and narrator-led guidance, no invented quotation. 

### Slide 5: A relay analogy

Copy: A teacher gives notes to group leaders. Each leader copies them for their group. The teacher handles fewer copies.

Highlight: Delegate the copying

Layout / illustration: Native editable diagram, stacked nodes connected in order. Diagram labels, top to bottom: Teacher → Leader A | Leader B → Group A | Group B.

### Slide 6: A cascading design

Copy: Arjun places intermediate replicas between the writer and downstream readers. Relays forward WAL.

Highlight: Cascading replication

Layout / illustration: Native editable diagram, stacked nodes connected in order. Diagram labels, top to bottom: Primary → Relay A | Relay B → Reader A | Reader B.

### Slide 7: The relay can fail

Copy: A failed relay can stop downstream WAL. Readers may still have older data. Protect freshness and reparent safely.

Highlight: More dependencies

Layout / illustration: Native editable diagram, stacked nodes connected in order. Diagram labels, top to bottom: Relay unavailable → Downstream WAL pauses → Stale reads or safe reroute.

### Slide 8: Arjun's revised decision

Copy: Start with efficient queries. Add replicas when justified. Use relay capacity, lag checks and recovery tests before scaling.

Highlight: Work shifts; it never vanishes.

Layout / illustration: Arjun portrait and key learning, with gold emphasis. 

### Slide 9: Arjun asks you

Copy: The primary commits 80% progress. A replica still shows 60%. Where should the next read go if it must be current?

Highlight: Think about read-your-writes.

Layout / illustration: Arjun portrait and question; leave answer for the audience. 

## Reel

# Reel — Day 022

45–60 seconds. Conversational narrator voiceover; no invented speech for Krishna.

### 0–3s

Voiceover: How can more database replicas slow the writer?

On-screen text: More replicas, slower writer?

Visual: Cover

### 3–14s

Voiceover: Arjun adds replicas to a learning platform, but each needs a WAL stream from the primary.

On-screen text: Direct fan-out

Visual: Primary to readers

### 14–25s

Voiceover: In a fictional example, 20 megabytes per second times fifty streams is a thousand megabytes per second.

On-screen text: 20 × 50 = 1,000 MB/s

Visual: Arithmetic and diagram

### 25–39s

Voiceover: With Krishna as his guide, Arjun explores relays: the primary sends to fewer replicas, and those send to others.

On-screen text: Cascading replication

Visual: Relay tree

### 39–50s

Voiceover: The cost moves to relays. A failed relay may leave downstream readers stale.

On-screen text: Lag and failure

Visual: Failed relay flow

### 50–58s

Voiceover: If a student needs their latest progress, would you trust a random replica?

On-screen text: Where would you read?

Visual: Arjun


## Story interactions

# Stories — Day 022

Poll: Would you add replicas without measuring writer bandwidth? Yes / Measure first

Quiz: Which approach reduces direct writer streams? A) Sharding every query B) Cascading replication C) More API workers. Answer: B; relays forward WAL.

Prediction: A relay fails. Can its readers instantly see new writes? Answer: not through that relay; their state may stop advancing.

## Accuracy check

The scenarios are illustrative and not OpenAI incidents. No production metrics are invented. Diagram abstractions omit internal implementation details. Verify PostgreSQL behaviors against the lesson references: [study guide](../README.md).

Next episode: Day 023: failover and fencing.
