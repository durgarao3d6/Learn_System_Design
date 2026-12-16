# Day 013 — Uber: A distributed rate-limiting system

> Archive note: Markdown adaptation of the available original chat lesson history. This is not a verbatim export.

[Uber's rate-limiting system](https://www.uber.com/us/en/blog/ubers-rate-limiting-system/), February 12, 2026.

## 1. Why does a production system need a limit?

A ride or delivery request can call multiple internal services. A sudden traffic surge can consume a shared service's CPU, connections and memory. Rate limiting protects capacity by controlling how much work can enter during a time interval. The point is not to reject users unnecessarily: it is to keep the remaining system healthy and preserve useful work.

- Rate limiting restricts arrivals over time.
- Throttling slows or delays work.
- Load shedding drops excess work to preserve capacity.
- Backpressure asks upstream systems to slow down.
- A circuit breaker stops calls likely to fail.
- Concurrency limiting caps simultaneous in-flight work, not simply requests per second.

### Algorithms

A fixed window counts requests in each interval. It is simple but allows bursts at a window boundary. A sliding window counts or estimates recent arrivals more smoothly, with additional bookkeeping. A token bucket replenishes at a defined rate and allows bursts up to its capacity; each accepted request spends a token.

With local counters, ten proxies may each allow 1,000 requests/s, producing 10,000 globally. A centralized counter can enforce a global budget but adds network calls and creates potential bottlenecks. Redis is one possible illustrative implementation, not a claim about Uber's final stack.

A service mesh helps implement policies between services. The data plane handles live traffic; the control plane distributes decisions and configuration.

## 2. Article analysis, in source order

### Introduction / Basic Rate Limiting

Uber reported a massive service environment: 80 million requests per second and more than 1,100 services. Large surges can be over fifteen times baseline. A distributed policy must react quickly without introducing a synchronous central dependency for every request.

### Problem / Vision

A static limit divided equally across proxies is inefficient under uneven load; a global decision based on stale counters can also overshoot when demand changes quickly. The goal is a practical global policy with local enforcement, scalable aggregation and enough agility to protect services.

### Architecture

The article describes a hierarchical approach involving proxies, zone aggregators and controllers.

~~~mermaid
flowchart TD
  C[Controller: global decisions] -->|Policy / ratio| Z1[Zone aggregator]
  C -->|Policy / ratio| Z2[Zone aggregator]
  Z1 <-->|Local reports and controls| P1[Proxy]
  Z1 <-->|Local reports and controls| P2[Proxy]
  Z2 <-->|Local reports and controls| P3[Proxy]
  P1 --> S[Protected service]
  P2 --> S
  P3 --> S
~~~

Teaching diagram of roles; actual placement and communication details are source-dependent.

### Rate Limiting Logic / Drop-by-Ratio

If estimated demand R is above the limit L, a conceptual probability of dropping an incoming request is:

p = max(0, 1 − L/R), for R > 0.

If a service receives 2,000/s against a limit of 1,000/s, p = 0.5. Different proxies can independently reject about half of arrivals on average. This works without requiring every request to contact the controller. It is probabilistic, not a strict instantaneous distributed quota.

~~~python
import random
random.seed(7)
demand, limit = 2000, 1000
p = max(0, 1 - limit / demand)
accepted = sum(random.random() >= p for _ in range(demand))
print(accepted)
~~~

### Transition / Final Design

Changing from one enforcement technique to another must consider policy correctness, rollout risk and stale estimates. A hierarchy reduces central work and avoids a round trip for every request. Measurement and propagation delays remain; the original discussion notes a roughly 2–3 second delay in the relevant feedback cycle.

Fail-open behavior can avoid turning the limiter into a systemwide outage, but it risks allowing damaging traffic through. Fail-closed protects capacity but can block legitimate requests when the control infrastructure fails. The right fallback depends on traffic criticality and risk.

### Operational Results

The article discusses a sudden increase from roughly 22,000 to 367,000 requests per second in a traffic-spike example. The lesson is to consider the *time dimension*: a system can have excellent steady-state accuracy and still temporarily overshoot when estimates lag demand. Read the original for scope and exact results.

## 3. Practice exercises

1. A limit is 800/s and demand is 2,000/s. Find the drop ratio.
2. Why is a fixed-window boundary risky?
3. What happens if one proxy receives 90% of traffic but quotas are equal?
4. Compare a synchronous central decision and local probabilistic enforcement.
5. What happens during a measurement delay after a traffic spike?
6. When should failing open be considered dangerous?

## 4. Answers

1. 1 − 800/2000 = 0.60, or approximately 60% dropped.
2. Requests can cluster at the end of one window and start of the next.
3. One proxy rejects while another has spare quota, wasting global capacity.
4. Central decisions offer coordination but cost per-request latency and capacity; local enforcement reduces those costs but depends on current estimates.
5. The old ratio may admit too much work until the new estimate arrives.
6. When admitted traffic can exhaust a critical shared dependency or violate a hard safety constraint.

## 5. Interview practice

- **Design a global rate limiter.** Explain policy configuration, local data-plane enforcement, distributed traffic aggregation, delay and fallback.
- **Why not simply use a single Redis counter?** Discuss latency, availability, hot keys and required throughput; a central counter can still be a good smaller-scale option.
- **What metrics matter?** Actual admitted and dropped traffic, demand, saturation, policy propagation latency, error rates and tail latency.

References: [Uber engineering article](https://www.uber.com/us/en/blog/ubers-rate-limiting-system/) · [Redis rate limiting](https://redis.io/learn/howtos/ratelimiting) · [Envoy rate limit filter](https://www.envoyproxy.io/docs/envoy/latest/configuration/http/http_filters/rate_limit_filter) · [Google SRE: Handling Overload](https://sre.google/sre-book/handling-overload/).
