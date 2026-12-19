# Interview practice


**How do you prevent overselling?** Choose the invariant, perform a conditional update and order creation atomically, verify affected rows, and use idempotency for retry. Consider multi-row constraints separately.

**Why use Serializable cautiously?** It protects more concurrency invariants but introduces coordination overhead and possible aborts. Measure retries and latency; keep transaction scope small.

**Can a read replica serve every query?** No. Lag and transaction boundaries matter; route reads according to required consistency and verify failure behavior.

