# Tech with Krishna — Day 019: Transaction isolation

**Draft for review only. Fictional scenario.** Audience: students, junior engineers and interview candidates.

Learning outcome: Explain why a read-compute-write race can oversell stock and how an atomic conditional update protects the invariant.

Framework: problem-agitate-solve, with Arjun as protagonist and Krishna as respectful visual mentor. Narrator explains the technical content; no invented Krishna dialogue or scripture.

## Five hooks

- Two buyers. One laptop. Both orders succeed?
- Can two correct SQL queries create a wrong order?
- Why did Arjun sell the last laptop twice?
- What happens when two customers buy at the same moment?
- The stock says zero. Why are there two orders?

Selected: **Two buyers. One laptop. Both orders succeed?**. It names a concrete paradox without spoiling the mechanism.

## Carousel (9 slides)

Portrait 1080 × 1350. Midnight indigo, peacock teal, warm gold and ivory. Consistent miniature-inspired Arjun and Krishna artwork.

### Slide 1: Two buyers. One laptop.

Copy: Arjun's first assignment: design a checkout system. Can both customers buy the last laptop?

Highlight: One remaining item

Layout / illustration: Shared original cover artwork: Arjun with laptop, Krishna as compassionate guide. 

### Slide 2: Arjun's first design

Copy: Read stock. If it is 1, create the order and write 0. Simple, right?

Highlight: Read, decide, write

Layout / illustration: Native editable diagram, stacked nodes connected in order. Diagram labels, top to bottom: Buyer A + Buyer B → Checkout API → Inventory row: 1.

### Slide 3: Both see stock = 1

Copy: A reads 1. B reads 1 before A commits. Both approve an order and write 0.

Highlight: Two orders. One item.

Layout / illustration: Native editable diagram, stacked nodes connected in order. Diagram labels, top to bottom: A reads 1 | B reads 1 → A writes 0 | B writes 0 → Stock = 0; orders = 2.

### Slide 4: Arjun has a question

Copy: How can both updates succeed if only one item exists? His mentor Krishna guides him to examine the whole transaction.

Highlight: Correctness, not just queries

Layout / illustration: Krishna artwork crop and narrator-led guidance, no invented quotation. 

### Slide 5: The invariant

Copy: Imagine a ticket counter: the clerk checks and removes the last ticket in one action. The next customer cannot buy it.

Highlight: Atomic check + update

Layout / illustration: Native editable diagram, stacked nodes connected in order. Diagram labels, top to bottom: First buyer → Check stock > 0 and decrement → Next buyer sees zero.

### Slide 6: The safer update

Copy: The database checks the condition and changes stock together. Arjun creates the order only when the update succeeds.

Highlight: UPDATE ... WHERE stock > 0

Layout / illustration: Native editable diagram, stacked nodes connected in order. Diagram labels, top to bottom: Try conditional update → One row changed? → Yes: order | No: sold out.

### Slide 7: Two buyers, safer result

Copy: The second updater waits, then checks the new stock. No row changes, so the second order is rejected.

Highlight: One confirmed order

Layout / illustration: Native editable diagram, stacked nodes connected in order. Diagram labels, top to bottom: A updates 1 to 0 → A commits → B rechecks: 0, no update.

### Slide 8: What Arjun learned

Copy: A correct final number can hide a wrong business outcome. Add the order in the same transaction and make retries idempotent.

Highlight: Protect the invariant

Layout / illustration: Arjun portrait and key learning, with gold emphasis. 

### Slide 9: Arjun asks you

Copy: The first buyer's request times out after COMMIT. Should the API place the order again?

Highlight: Think about idempotency

Layout / illustration: Arjun portrait and question; leave answer for the audience. 

## Reel

# Reel — Day 019

45–60 seconds. Conversational narrator voiceover; no invented speech for Krishna.

### 0–3s

Voiceover: Two buyers. One laptop. How did Arjun sell twice?

On-screen text: 1 item / 2 orders

Visual: Cover; quick stock diagram

### 3–12s

Voiceover: His checkout reads stock, then writes the new value. Both requests read one before either finishes.

On-screen text: A reads 1; B reads 1

Visual: Two editable lanes

### 12–23s

Voiceover: The stock ends at zero, but both orders are approved. Arjun turns to Krishna for guidance.

On-screen text: Wrong business result

Visual: Mentor artwork; narrator only

### 23–38s

Voiceover: An atomic conditional update checks stock and decrements together. Only create the order if a row changed.

On-screen text: WHERE stock > 0

Visual: Conditional flow

### 38–48s

Voiceover: The other buyer waits, rechecks the new value and gets sold out. Keep order creation in the transaction.

On-screen text: One confirmed order

Visual: Before/after

### 48–57s

Voiceover: What happens if the response gets lost after commit?

On-screen text: Should we retry?

Visual: Arjun question


## Story interactions

# Stories — Day 019

Poll: Would you use separate read and write queries for stock? Yes / Only with protection

Quiz: Two buyers both read stock=1. Which design prevents overselling in the shown case? A) Cache stock B) Atomic conditional update C) More API workers. Answer: B.

Prediction: If stock is 0 after a competing committed update, how many rows match WHERE stock > 0? Answer: zero. Do not create the order.

## Accuracy check

The scenarios are illustrative and not OpenAI incidents. No production metrics are invented. Diagram abstractions omit internal implementation details. Verify PostgreSQL behaviors against the lesson references: [study guide](../README.md).

Next episode: Lock contention: what happens when the winning transaction holds the stock row too long?

## Downloads

- [Instagram_Carousel.pptx](Instagram_Carousel.pptx)
- [Instagram_Carousel.zip](Instagram_Carousel.zip)
- [Instagram_Drafts_Day_019.pdf](Instagram_Drafts_Day_019.pdf)
