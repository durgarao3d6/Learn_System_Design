## Practice independently

### 1    Index choice

Why might a report reading 95% of a table skip an index?

### 2    Joins

Which two columns connect the lesson and its author?

### 3    Concurrency

What tells the second student the seat was taken?

### 4    MVCC

How can a long-running reader increase table size?

### 5    Pool limits

How many queries per second can 12 connections handle at 80 ms each in the idealized model?

### 6    Cache misses

How many shared fetches for 100 requests across 10 cold keys?

### 7    Replication

Why might a saved change appear to disappear?

### 8    Sharding

What happens if one school owns 80% of the data?

## Answers

### Answers 1 to 4

1. Sequential access can be cheaper than many table lookups. 2. lessons.author_id matches authors.id. 3. The conditional update returns zero rows. 4. An old snapshot may still need old row versions, delaying cleanup.

### Answers 5 to 8

5. 12 / 0.08 = 150 queries per second. 6. Ten, assuming a single coordination scope and one successful fetch per key. 7. The replica may still be replaying earlier changes. 8. School-based partitioning leaves a disproportionately large shard.

