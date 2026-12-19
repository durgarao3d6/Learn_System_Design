# Stories — Day 020

Poll: What do you inspect first if an UPDATE is waiting? CPU / Blocking transaction

Quiz: Which change directly reduces time the stock row is held? A) More API workers B) Move remote I/O outside a safe reservation transaction C) Longer timeout. Answer: B.

Prediction: 100ms hold time implies what ideal serial limit? Answer: 10 updates/sec, excluding overhead.
