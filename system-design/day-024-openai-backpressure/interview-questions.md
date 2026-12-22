# Interview questions
1. **Rate limit or concurrency limit?** Rate limits control starts per interval; concurrency limits cap work in flight. Use both because slower service increases in-flight work at a fixed arrival rate.
2. **Why jitter?** Exponential backoff increases delay after repeated failures; random jitter spreads retries across time. Neither replaces a retry budget or deadline.
3. **How do you protect critical traffic?** Separate priority capacity, reject optional work early, limit expensive query classes, monitor saturation and recover gradually. Avoid bypass paths that defeat the budget.
