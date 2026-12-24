## 10. Interview preparation

**Q1: Why can adding a nullable column still cause an outage?** The change may be metadata-only but still require a strong table lock. A long transaction can delay it; queued work can amplify latency. Protect acquisition with bounded timeouts and monitor locks.

**Q2: How do you backfill 100 million rows safely?** Separate the schema change from data migration, use compatibility code and a monitored checkpointed worker. Commit small indexed ranges, throttle based on production capacity, retry conditionally, reconcile concurrent writes and validate before cutover.

**Q3: What is the trade-off of CREATE INDEX CONCURRENTLY?** It permits ordinary writes during the build, but takes extra work, may wait on transactions, still consumes resources, and has failure cleanup requirements. It is not equivalent to a lock-free operation.

