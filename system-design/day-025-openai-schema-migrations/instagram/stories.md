## Stories

Poll: One giant UPDATE or small monitored batches? Explain: small batches bound transaction size and provide pause points, but still need concurrency control.

Quiz: Which is true about metadata-only changes? A) Never take locks. B) May still need a conflicting lock. Answer B.

Prediction: Backfill 100 million rows at 1,000 rows/s, paused half the time. Answer about 55.56 hours under the stated simplified assumptions.

