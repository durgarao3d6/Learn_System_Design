# Exercises
## Questions
1. Capacity is 800 queries/s and arrivals are 1,000/s. How much backlog accumulates in five seconds?
2. 600 requests/s each make one query; 40% retry once. What is offered load?
3. A query costs 20 CPU-ms and another costs 1 CPU-ms. Why is a uniform request limit insufficient?
4. What happens if a timeout does not cancel database work?
## Answers
1. 1,000 queries, assuming no rejection or abandonment and constant service.
2. 840 queries/s. A system sized for 800/s is overloaded.
3. Equal counts can consume twentyfold different CPU budgets; use cost-aware limits and separate expensive query classes.
4. The original may continue while a retry starts, increasing concurrency. Propagate cancellation where supported and bound retries; cancellation is not proof a write did not commit.
