# Day 009 — Netflix: Real-time distributed graph, part 1

> Archive note: Markdown adaptation of the available chat lesson history. This is not an exact export of the complete original message.

[How and why Netflix built a real-time distributed graph — Part 1: Ingesting and processing data](https://netflixtechblog.com/how-and-why-netflix-built-a-real-time-distributed-graph-part-1-ingesting-and-processing-data-80113e124acc) — Adrian Taruc and James Dalton, October 17, 2025.

## Foundations: moving events and building a graph

A graph represents entities as nodes and relationships as edges. For a streaming service, an illustrative entity might be a viewer or a title. A viewing event is a fact about something that happened; it is not necessarily the same thing as the desired materialized graph state.

~~~json
{"event_id":"e1","user_id":"u1","title_id":"t1","type":"view"}
~~~

Synchronous work blocks a caller until finished; asynchronous processing sends events to another system where consumers work independently. Kafka provides durable partitioned logs. A topic is a named stream; partitions divide it into independent ordered logs; a broker hosts partitions; offsets indicate positions. Ordering is generally per partition, not across a whole topic.

If a producer supplies 1 million events/s and consumers process 900,000/s, lag grows by 100,000 events per second. After 30 seconds it is 3 million events. Backpressure is how downstream capacity limits propagate rather than allow queues and memory to grow without bound.

A batch job processes bounded data periodically. A stream processor such as Apache Flink continuously processes arriving records, retains keyed state and uses checkpointing to support recovery. State might track whether a node or edge has already been emitted; a checkpoint stores a recoverable view of progress and state. The exact delivery guarantee also depends on the producer and sink.

~~~mermaid
flowchart LR
  A[Event producers] --> K[(Kafka topics)]
  K --> F[Flink processing and state]
  F --> N[Node updates]
  F --> E[Edge updates]
  N --> G[(Graph storage)]
  E --> G
~~~

This is a teaching-level flow, not a complete Netflix topology.

## Article walkthrough

### Introduction

Netflix needs relationships between entities to be accessible efficiently. The first part focuses on ingestion and preparation rather than online graph query serving.

### Ingestion and Processing

The system translates source-domain events into graph updates. A record may produce several updates, creating amplification. Netflix's article reports around one million incoming messages per second per topic in the discussion of system scale and more than five million outgoing messages per second. Consult the original for precise measurement scope; the two figures are not necessarily a universal fixed ratio.

### Kafka as Ingestion Backbone

Kafka separates producers from graph updates and enables independent consumption. Schemas such as Avro help communicate a structured contract across teams. Historical data retained through Iceberg supports recovery or reprocessing beyond a live stream's practical retention window. Kafka retention is not the same thing as durable historical storage.

### Processing Data with Apache Flink

Flink transforms streaming records into graph data. State, checkpointing and deduplication can reduce redundant updates. A key distinction is between counting events and maintaining a set of current relationships; two viewing events may refer to the same edge without being duplicate events.

### From One Job to Many: Scaling Flink the Hard Way

A single job that processes many unrelated workloads can share capacity and failure domains. Separate jobs let teams scale and operate workloads independently, while adding orchestration and operational complexity. When one input slows, lag must be measured and managed instead of assumed away.

### Acknowledgements

Read the source's acknowledgements and the remaining article itself before continuing to the storage and query-serving case studies. 

## Worked examples

At 1,000,000 events/s and 500 bytes/event, the illustrative raw bandwidth is 500 MB/s, or 43.2 decimal TB/day before replication, compression, metadata or overhead. If each incoming event creates five outgoing mutations, processing capacity must account for five million updates/s. This is illustrative arithmetic.

~~~python
events = [
    ("u1", "t1"), ("u1", "t2"), ("u2", "t1"),
    ("u2", "t3"), ("u3", "t4"), ("u1", "t1")
]
nodes, edges = set(), set()
for user, title in events:
    nodes.update([("user", user), ("title", title)])
    edges.add((user, "VIEWED", title))
print(len(nodes), len(edges))  # 7 nodes, 5 edges
~~~

The set rejects a repeated relationship, not necessarily a repeated business event. A production system would define identity, ordering and update semantics explicitly.

## Exercises

1. Incoming rate 1M/s, processing 900k/s: backlog after 30 seconds?
2. Three output mutations per input at 1.2M events/s: output throughput?
3. 1.2M events/s at 500 bytes: raw daily volume?
4. Why shouldn't an event counter use the same deduplication key as a unique viewed relationship?

## Answers

1. 3M records.
2. 3.6M mutations/s.
3. 51.84 TB/day (decimal, ignoring overhead).
4. Repeated viewing can legitimately increment a counter while the corresponding graph edge remains unique.

## Interview practice

- **Why Kafka and Flink together?** Kafka buffers/replays a stream; Flink transforms it with state and recovery mechanisms.
- **How do you recover if a consumer fails?** Restore state and offsets from a checkpoint, then replay; ensure sink semantics avoid corrupting graph state.
- **What is write amplification?** One logical event causes multiple downstream mutations; capacity planning must count those operations.

References: [Original article](https://netflixtechblog.com/how-and-why-netflix-built-a-real-time-distributed-graph-part-1-ingesting-and-processing-data-80113e124acc), [Kafka documentation](https://kafka.apache.org/documentation/), [Flink documentation](https://flink.apache.org/), [Apache Iceberg](https://iceberg.apache.org/).
