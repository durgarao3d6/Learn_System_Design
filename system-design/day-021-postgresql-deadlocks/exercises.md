# Exercises


1. Give an ordinary wait that is not a deadlock.
2. Draw a wait-for cycle among T1, T2 and T3.
3. If T2 is aborted after debiting B, why doesn't its partial transfer persist?
4. Does consistent ordering prove an entire application will never deadlock?
5. How does an immediate retry storm worsen latency?
6. Why does a saga differ from a single ACID transaction?

## Answers

1. T1 waits for T2, which can commit independently.
2. T1 waits for T2, T2 waits for T3, T3 waits for T1.
3. PostgreSQL rolls back its uncommitted updates and releases locks.
4. No; it prevents cycles among resources that all code paths lock in that order, but other dependencies can create cycles.
5. It increases offered traffic and consumes connections during an existing bottleneck.
6. It divides work into separately committed steps and compensations; intermediate states may be visible and compensation has business-specific meaning.

