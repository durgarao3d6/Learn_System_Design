# Interview practice


**What is a deadlock?** A cycle of conflicting waits. Illustrate two opposite-order transactions, then detection, rollback and safe retry.

**How do you prevent deadlocks?** Adopt consistent resource ordering, shorten transaction scope and use appropriate lock modes. Detect, log and handle any remaining errors.

**What if commit acknowledgement is lost?** The operation may already have committed. Use persistent idempotency keys, an authoritative status lookup and reconciliation before attempting another business effect.

