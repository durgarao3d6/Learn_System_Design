# Day 023 — Interview practice

**1. How would you design a highly available single-writer database?** Maintain an eligible standby, coordinate authority, fence the old writer, promote safely, refresh routing and restore redundancy. Discuss failure detection uncertainty, RTO/RPO and independent read routes.

**2. Why can failover create split-brain?** A partition can make the old writer invisible to the monitor while still serving clients. Promoting without enforcement allows divergent histories. Establish authority and fence stale writes; a health check or endpoint update by itself is insufficient.

**3. How do synchronous and asynchronous replication affect recovery?** Asynchronous replication can acknowledge commits not yet replicated, risking loss on promotion. Synchronous acknowledgement can reduce that risk with eligible replicas and correct settings but increases latency and may block commits when replicas are unavailable. Neither eliminates the need for fencing.
