## Story interactions

### Poll

When your class opens a lesson together, what do you notice first? Choose slow loading or missing content. This is a preference poll.

### Quiz

100 simultaneous misses for the same key. One successful shared fetch. How many database reads? One. The followers reuse the leader’s result.

### Prediction

100 students open ten different cold lessons. With one successful fetch per key across all servers, ten reads are needed.

### Technical review

The classroom is fictional. A local lock on each server may still allow duplicate reads across servers. A failed leader may trigger retries. Check that diagrams distinguish requests from database reads and show only shareable data.

### Next episode

What happens when every database connection is already busy? Follow one student into the connection pool queue.