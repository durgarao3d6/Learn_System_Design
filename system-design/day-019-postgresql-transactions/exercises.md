# Exercises


1. Why is a final stock of zero compatible with two incorrectly approved orders?
2. Distinguish a database snapshot from a lock.
3. Why might an asynchronous replica be inappropriate for a transactional stock decision?
4. If 60 operations/s each hold a transaction open for 100 ms, estimate typical concurrent operations under stable conditions.
5. Which transaction failure should be retried as an entire unit?
6. Explain why a timeout after COMMIT requires idempotency.

## Answers

1. Both operations may write the same computed value; the state hides the double approval.
2. A snapshot defines visible versions; a lock coordinates conflicting use.
3. Replica replay may lag, and a read on another connection does not share the writer transaction.
4. Little's law: 60 × 0.1 = about six concurrent operations, assuming stable averages.
5. Serialization failures require restarting the transaction, including reads and decisions; do not continue an aborted transaction.
6. The client may not know whether commit succeeded. A stable request key prevents duplicate business effects.

