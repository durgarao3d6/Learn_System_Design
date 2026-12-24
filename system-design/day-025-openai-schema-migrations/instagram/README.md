# Tech with Krishna — Day 025

**Recovery edition; original scheduled Instagram section unavailable.** Fictional learning-platform story for review only. Audience: freshers, students and interview candidates. Outcome: explain why production migrations need compatibility, bounded locks and throttled backfills. Framework: problem, agitation, solution.

## Five hooks

- Can one SQL command stop an app?
- Why can a simple database change slow everyone down?
- What if your overnight update takes a week?
- How do you change a database while people use it?
- Why does adding a column need a rollback plan?

Selected: **Can one SQL command stop an app?** It connects a simple instruction to a surprising production consequence without promising that every schema change causes an outage.

Art: 1080 × 1350, midnight indigo #101638, peacock teal #45D6C2, warm gold #FFD16B, ivory #FFF8E8. Reuse the original series Arjun and Krishna artwork for consistency. No invented Krishna dialogue. Narrator explains the technical content.

## Carousel

### Slide 1 — Can one SQL command stop an app?

Copy: Arjun must add display names to a busy learning platform. Why not change every record tonight?

Highlight: Can one SQL command stop an app?

Layout: Arjun at laptop with Krishna as compassionate visual mentor; original miniature art.

### Slide 2 — Arjun's first design

Copy: Change the column. Update every existing student in one giant transaction.

Highlight: One large migration

Layout: Editable native diagram. Schema change → Update every row → Commit. Parallel choices only where indicated.

### Slide 3 — Students cannot load courses

Copy: A waiting schema lock may delay new queries. A huge backfill can also consume database capacity.

Highlight: Latency and timeouts

Layout: Editable native diagram. Long transaction holds lock → Migration waits → New queries may queue. Parallel choices only where indicated.

### Slide 4 — Arjun is confused

Copy: The SQL was simple. Why did the app slow down? Krishna guides him to think about shared resources.

Highlight: Arjun is confused

Layout: Krishna portrait; narrator-led guidance.

### Slide 5 — Renovating a busy library

Copy: Close every shelf at once, or move books in small sections while readers keep using the library?

Highlight: Keep the service usable

Layout: Editable native diagram. Old shelf remains usable → Move one batch → Check progress. Parallel choices only where indicated.

### Slide 6 — Expand, then migrate

Copy: Add the new field. Deploy compatible code. Copy old values in small monitored batches.

Highlight: Expand → migrate

Layout: Editable native diagram. Add nullable display_name → Compatible writes + reads → Throttled backfill. Parallel choices only where indicated.

### Slide 7 — When should the job pause?

Copy: If latency or replica lag rises, pause. Resume from a checkpoint when capacity returns.

Highlight: Protect foreground traffic

Layout: Editable native diagram. Check production health → Healthy: run batch | Saturated: pause. Parallel choices only where indicated.

### Slide 8 — Arjun's revised design

Copy: Validate data after old writers drain. Switch reads. Remove the old field only after the rollback window.

Highlight: Safe cutover

Layout: Editable native diagram. Reconcile and validate → Switch reads → Contract later. Parallel choices only where indicated.

### Slide 9 — Arjun asks you

Copy: If a backfill can finish tonight but slows every student's request, would you choose speed or stability?

Highlight: What would you monitor?

Layout: Arjun portrait with audience question.

## Reel (55 seconds)

- 0–3s: Can one SQL command stop an app? | One SQL command? | Arjun at laptop.
- 3–12s: Arjun has to add display names while students use the platform. He plans one giant update. | One large migration | SQL and database.
- 12–22s: A schema lock may queue requests. Updating millions of rows can consume I/O and generate WAL. Students wait. | Locks and load | Lock queue.
- 22–34s: Krishna helps him think about a busy library. Move one section at a time while other readers continue. | Small batches | Library analogy.
- 34–48s: Arjun adds a compatible field, backfills slowly, checks latency and replica lag, then validates and switches reads. | Expand, migrate, contract | Flow diagram.
- 48–55s: Would you finish quickly or protect students' requests? What would you monitor? | Your decision | Arjun.

## Stories

Poll: One giant UPDATE or small monitored batches? Explain: small batches bound transaction size and provide pause points, but still need concurrency control.

Quiz: Which is true about metadata-only changes? A) Never take locks. B) May still need a conflicting lock. Answer B.

Prediction: Backfill 100 million rows at 1,000 rows/s, paused half the time. Answer about 55.56 hours under the stated simplified assumptions.

## Accuracy and next episode

This is a fictional scenario, not an OpenAI incident. Metadata-only operations may still take locks. Concurrent index builds consume resources. A fallback read alone does not reconcile old writers. The source does not disclose OpenAI's timeout mechanism or backfill rates. Next: database observability.


## Downloadable drafts (not published)

- [Instagram_Drafts_Day_025.pdf](Instagram_Drafts_Day_025.pdf)
- [Instagram_Carousel.pptx](Instagram_Carousel.pptx)
- [Instagram_Carousel.zip](Instagram_Carousel.zip)
