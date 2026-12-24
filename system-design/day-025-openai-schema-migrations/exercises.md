## 9. Practical exercise

1. A hypothetical table is 500 GB. At 100 MB/s, what ideal rewrite duration do you calculate? Why is this not an outage estimate?
2. A backfill has 100 million rows and a 1,000 rows/s budget. How much ideal time is needed? What if half the wall-clock time is paused?
3. Draw the lock wait chain for a long read, a waiting exclusive migration, and a new read. Why may the new read wait?
4. Your old application writes full_name after your backfill copied it into display_name. What goes wrong and how would you reconcile?
5. A concurrent index build causes high replica lag. Name two actions and one important limitation.
6. Explain when to remove the old schema after a compatibility rollout.

## Answers

1. 5,000 seconds, or 83.33 minutes. This assumes constant effective throughput, decimal units, no contention, and ignores lock acquisition, logging, indexing, and cleanup. It cannot establish actual downtime.
2. 27.78 hours ideally, or 55.56 hours at 50% active time. Real inputs need measurement.
3. A long transaction holds a conflicting lock; the exclusive request waits; new conflicting requests may queue behind it. Bound acquisition time, limit retry rate and investigate the holder.
4. The new field may become stale. Keep old field authoritative until all legacy writers drain, atomically dual-write in compatible code where possible, reconcile correctly against the authoritative representation and validate before switching reads.
5. Pause other background jobs and/or cancel the build if necessary, while measuring live workload and replication. A failed concurrent index build may leave an invalid index; inspect it and use the appropriate cleanup procedure.
6. Only after dependencies and old writers have drained, correctness is validated, and the rollback window is closed. Destructive removal has different recovery implications from rolling back code.

