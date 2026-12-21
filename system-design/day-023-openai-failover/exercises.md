# Day 023 — Exercises

## Questions (attempt before reading answers)

1. In the timeline in the lesson, calculate observed write downtime and explain why zero RPO is not assured.
2. A heartbeat from A stops. A is still processing customer writes. What must occur before B becomes the authoritative writer?
3. A student saves enrollment, gets a timeout and retries. Why can the retry be unsafe? Propose a design.
4. A standby has received and persisted WAL through LSN 900, but replayed through 850. Does 50 units of replay gap necessarily imply those changes are lost?
5. A cascading relay goes down. Which descendants may still serve reads? What routing and recovery actions are needed?
6. After a failover, the old primary is back online. What must happen before it becomes part of the cluster again?

## Worked answers

1. 18 seconds, from failure to validated write restoration. The last durable replica state is at -2 seconds; later acknowledged transactions might be absent. RPO is a target, not a guaranteed measured result.
2. Establish authority and enforce fencing at the writer/resource level so old A cannot accept authoritative writes even if reachable.
3. The first operation might have committed. Use a unique operation identifier stored atomically with the effect, bounded retries, and reconciliation for ambiguous cross-system outcomes.
4. No. The durable WAL may be replayed during promotion. Check the eligible timeline and available WAL; position difference is not automatically a duration.
5. Descendants may still answer stale-tolerant queries, but freshness-sensitive reads should be rerouted or rejected. Reparent safely to an authoritative upstream with required WAL; rebuild if necessary, and prevent surviving replicas from overload.
6. Keep A fenced, assess divergent transactions, rewind or rebuild as appropriate on the authoritative timeline, configure it as a standby, and verify catch-up. Restore redundancy before declaring the system fully healthy.
