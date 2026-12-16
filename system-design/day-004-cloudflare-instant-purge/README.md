# Day 004 — Cloudflare: Instant Purge

> Archive note: Structured Markdown adaptation of available Day 004 chat lesson history; the complete verbatim chat response is not available as an export.

Original engineering article: [Instant Purge: invalidating cached content in under 150ms](https://blog.cloudflare.com/instant-purge/) — Alex Krivit, Tim Kornhammar, Connor Harwood, September 24, 2024.

## 1. Learn the problem

A content delivery network (CDN) caches responses nearer to users. A cache hit avoids an origin request; a miss must fetch from the origin. This improves latency and origin capacity but creates a question: how do you remove outdated content when the origin changes?

Imagine a store updates a product price from ₹500 to ₹400. A customer seeing the old cached price has a different experience from a customer hitting the origin. Time to live (TTL) bounds ordinary freshness; purge explicitly invalidates cached content before expiration. Eviction removes entries due to cache capacity policy. Revalidation checks whether content is still current. These are related but distinct.

~~~mermaid
flowchart LR
  U[Browser] --> C[CDN cache]
  C -->|Miss| O[Origin]
  O -->|Response| C
  C -->|Hit| U
~~~

A cache key identifies an entry; tags can associate many entries with a product, tenant or category. A purge by tag requires discovery of the matching keys. An inverted index maps a tag back to the keys associated with it.

~~~python
from collections import defaultdict
tag_index = defaultdict(set)
tag_index["product-42"].update(["/product/42", "/offers/42"])
for key in tag_index["product-42"]:
    print("invalidate", key)
~~~

This is a miniature example, not Cloudflare's implementation.

## 2. Read the engineering case

The older lazy-purge approach did not instantly reclaim all stored data: an invalid entry could remain on disk until accessed or removed. Active purging finds entries and removes them. A global index would have to track changing cache entries across many machines, with substantial coordination overhead. The reported design instead uses machine-local indexing.

Cloudflare describes CacheDB, implemented in Rust and built on RocksDB, to store index metadata. A purge is represented as pending work; the proxy consults pending purge state, so it can avoid serving invalid entries while physical deletion proceeds. The background processing reclaims space without making every foreground request perform a large deletion.

~~~mermaid
flowchart TD
  P[Purge command] --> Q[Pending purge queue]
  Q --> X[Cache proxy checks pending state]
  Q --> W[Background deletion worker]
  W --> D[(Cache data)]
  W --> I[(Machine-local CacheDB index)]
  X --> D
~~~

The diagram is a conceptual rendering of the article's mechanism, not a complete production topology.

### Before and after

| Lazy invalidation | Active local purge |
| --- | --- |
| Mark invalid; reclaim later | Discover matching keys and delete |
| Can leave unused cache entries occupying disk | Frees space sooner |
| Less immediate deletion work | Requires efficient local metadata and deletion coordination |

Reported median purge latency improved from 1,570 ms to 149 ms, approximately a 90.5% reduction. A median (P50) is not the maximum; a user should also care about the tail. The source should be read to understand measurement context and the wider deployment.

## 3. Reading checkpoints

- Why isn't waiting for TTL adequate for every product?
- What makes matching a tag different from looking up one URL?
- Why can per-machine state be easier to maintain than a global catalogue?
- How can readers reject stale entries before deletion is finished?
- Which article metrics refer to purge performance rather than client page-load latency?

## 4. Exercises and answers

1. A cache item has a TTL of one hour. Why might it need an immediate purge? **Answer:** Its origin content may change or require urgent removal before expiration.
2. If a tag has 100 entries, will a direct mapping from key to value identify them efficiently? **Answer:** Not by itself; an inverted tag-to-keys index can avoid scanning every entry.
3. Distinguish eviction and purge. **Answer:** Eviction is capacity management; purge is explicit invalidation.
4. Is median latency a worst-case guarantee? **Answer:** No. Measure percentiles and distribution.
5. How can a pending queue protect reads? **Answer:** The serving path checks invalidation state while asynchronous deletion completes.

## 5. Interview questions

- **Design a CDN purge by tag:** Explain key lookup, local inverted indexes, propagation, ordering, deletion and freshness checks.
- **Why not a single index for every cache machine?** Discuss coordination, throughput, failed machines and the cost of tracking local mutations globally.
- **When is lazy purge reasonable?** When immediate physical reclamation is unnecessary and logical invalidation meets freshness goals; weigh disk usage against deletion cost.

## References

[Cloudflare article](https://blog.cloudflare.com/instant-purge/) · [Cloudflare caching documentation](https://developers.cloudflare.com/cache/) · [RocksDB](https://rocksdb.org/)

Next: distributing purge commands around the world (Day 005).
