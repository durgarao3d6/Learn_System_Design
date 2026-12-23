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

## Downloadable files

- [Drafts PDF](Instagram_Drafts_Day_024.pdf)
- [Editable carousel](Instagram_Carousel.pptx)
- [Nine matching PNGs](Instagram_Carousel.zip)

The export refines several highlights, the eligibility wording and diagrams for clarity while preserving the original story. See the drafts PDF for the final copy.
