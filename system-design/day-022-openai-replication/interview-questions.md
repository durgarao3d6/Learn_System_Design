
**How do you scale reads?** Start with query efficiency, cache suitable data, route eligible reads to replicas, monitor lag and reserve failure headroom. Explain consistency requirements before routing.

**Why use cascading replication?** Reduce primary fan-out by delegating shipping. Trade primary bandwidth for relay capacity, additional dependencies and more complicated failover.

**How do you provide read-your-writes?** Keep the relevant read on the authoritative writer or wait for a verified replay barrier on the chosen replica. Bound waiting and define fallback. Do not promise zero lag.

