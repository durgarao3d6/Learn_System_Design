# Interview practice


**How do you investigate a slow checkout?** Trace the request, identify waiting resource, examine blockers and transaction age, test the suspected causal path and apply a safe mitigation.

**Why do we avoid I/O inside transactions?** It extends lock and connection ownership unpredictably; move external operations into a durable multi-step workflow when correctness allows.

**Does PgBouncer solve locks?** No. Pooling improves connection reuse and bounds database concurrency; optimize transaction scope and contention separately.

