# Reel (55 seconds)
0–3s: Can retries crash an app? | Hook | Arjun at laptop.
3–13s: Arjun builds exam registration. Every timeout causes another attempt. | Immediate retry | API to database loop.
13–24s: In our fictional example, 600 requests plus 240 retries exceed capacity of 800. Students wait longer. | 840 > 800 | Queue grows.
24–35s: With Krishna as his visual mentor, Arjun studies a crowded counter. Rejoining the queue adds work. | Backpressure | Clerk analogy.
35–47s: He limits admissions, reserves critical capacity and retries only within a deadline, with jitter. | Limit, wait, stop | Gate diagram.
47–55s: Arjun asks: if latency doubles, is the same request rate safe? | Your decision? | Arjun.
