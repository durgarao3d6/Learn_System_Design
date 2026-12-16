# Interview practice

### Interview 1. Why not double the pool?

First measure database saturation. More concurrency can increase contention and hold time, reducing throughput.

### Interview 2. Can a cache make outages worse?

Yes. Simultaneous expiry can expose the database to duplicate work. Share in-flight requests and bound retries.

### Interview 3. Can replicas solve write overload?

They can move eligible reads away from the primary. The primary still processes writes. Examine write volume, unnecessary updates and partitioning options.