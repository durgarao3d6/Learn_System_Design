# Exercises


1. Why can an ordinary reader succeed while an updater waits?
2. A hold time is 50 ms; estimate maximum serial updates/s on a hot row. What if it becomes 500 ms?
3. How can a network call inside a transaction increase pool pressure?
4. Differentiate lock_timeout and statement_timeout.
5. Why is staggered retry preferable to immediate synchronized retry?
6. Which measures would distinguish a lock bottleneck from CPU saturation?

## Answers

1. MVCC may expose a committed version without waiting for an incompatible row-level write; a conflicting writer needs coordination.
2. Approximately 20/s, then 2/s in an idealized serial model.
3. The holder delays competing work and occupies its connection longer, increasing queueing.
4. The former limits lock acquisition waits, the latter covers statement execution including waiting.
5. Jitter spreads attempts; bounded retries avoid adding unlimited demand.
6. Compare lock wait events, blocker relationships, transaction age, CPU utilization, query runtime and pool occupancy.

