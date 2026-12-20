
1. A writer generates 12 MB/s of WAL. Estimate direct payload to 30 replicas and to three relays.
2. A replica receives WAL promptly but replays slowly. Which stage is behind?
3. A user changes a permission and immediately reads it. Is a random asynchronous replica sufficient?
4. A relay fails. What happens to downstream freshness and how should routing respond?
5. Explain why adding a replica does not increase the single writer's write capacity.

## 7. Answers
1. 360 MB/s versus 36 MB/s, excluding overhead. Downstream links still carry the remaining copies.
2. Replay/apply is behind; compare received, flushed and replayed positions and inspect resource contention.
3. No. Use an authoritative read or a verified consistency barrier; security-sensitive authorization should fail safely.
4. Descendants can stop advancing. Remove them from freshness-sensitive routing, recover or reparent safely and avoid overwhelming survivors.
5. Every write still goes through the same primary; extra readers can even add WAL shipping cost.

