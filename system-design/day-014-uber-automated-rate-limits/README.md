# Day 014 — Uber: Automating rate limits

> Archive note: Markdown adaptation of available original chat lesson history, not a verbatim export.

Original reading: [Uber’s Rate Limiting System](https://www.uber.com/us/en/blog/ubers-rate-limiting-system/), February 12, 2026 — Chien-Chih Liao, Rahul Gutal, Smit Sheth and Ying Jiang. This lesson continues the article’s automated configuration discussion.

## 1. Prerequisites: from enforcement to policy

A rate limiter is only as useful as its configured rate. Too low and healthy traffic is rejected; too high and it fails to protect a downstream service. Demand is the offered traffic, capacity is the work a service can sustain, and a limit is the policy decision about admitted traffic. These are not interchangeable.

Monitoring traffic patterns over time can help set policies. A historical traffic estimate P and illustrative headroom fraction b suggest L = P(1+b), but this does not establish actual safe capacity. If P = 10,000/s and b = 0.2, L = 12,000/s. If measured capacity is below this, the formula by itself is unsafe.

~~~yaml
# Illustrative configuration only
service: catalogue
environment: production
strategy: historical
headroom: 0.20
max_limit: 12000
~~~

Observability means gathering and interpreting metrics, logs and traces to understand the system. Metrics may arrive late, contain errors, or reflect seasonal traffic; controllers need safeguards before altering production configurations.

## 2. Article walkthrough

### Configuring Limits

Manual configuration requires owners to estimate a suitable rate and keep it updated. Different service traffic profiles demand different policies. The global rate limiter (GRL) enforces a configured policy; a separate rate limit configurator (RLC) determines how the limit should evolve.

### Automating Rate Limits — The Challenge

Traffic changes over daily cycles, events and product growth. Simply learning from past peaks can overshoot if a spike is anomalous or if service capacity changes. Missing signals must not automatically be interpreted as zero demand. A bad recommendation applied broadly can have a large blast radius.

### The Solution: Rate Limit Configurator

~~~mermaid
flowchart LR
  M[Metrics] --> R[RLC: calculate candidate limit]
  C[Policy configuration] --> R
  R --> V[Validation / safeguards]
  V --> G[GRL: enforcement]
  G --> S[Service]
  S --> M
~~~

This is a logical feedback loop, not a claim about every internal component. Observations guide a new rate policy; enforcement remains a distinct concern.

### Extensible Design

Different policy implementations can share an interface. A historical strategy uses past observed traffic; a predictive strategy uses a forecast; fixed configuration is a baseline or fallback. These examples show the principle of extensibility and are not a reproduction of Uber's code.

~~~python
class HistoricalPolicy:
    def limit(self, peak, headroom=0.2):
        return round(peak * (1 + headroom))

class PredictivePolicy:
    def limit(self, forecast, headroom=0.2):
        return round(forecast * (1 + headroom))

class FixedPolicy:
    def __init__(self, value):
        self.value = value
    def limit(self, *args):
        return self.value

def validate(candidate, minimum, maximum):
    return max(minimum, min(candidate, maximum))
~~~

A production validation layer needs to consider more than numeric bounds: data quality, change rate, service-specific constraints, current policy and rollback.

### Shadow Mode and Validation

Shadow mode computes a candidate configuration without applying it to real traffic. Compare predicted admissions and drops against observed outcomes and the current policy. This helps discover a flawed strategy before it becomes an incident. It cannot establish every future failure mode; staged rollout and monitoring still matter.

### Impact / Next Steps / Conclusion

The case study emphasizes automating policy maintenance rather than requiring every team to adapt limits manually. Keep distinct the capabilities described as deployed and future improvements; the lesson archive does not retain exact impact figures or the full wording of future plans, so consult the original source rather than infer measurements.

## 3. Failure walkthroughs

- Missing metrics: retain a known safe policy or use a well-defined fallback, rather than treat absent traffic as zero.
- Outlier traffic: bound changes and investigate, rather than learn a permanent policy from one unusual peak.
- Bad global rollout: validate in shadow mode, stage deployment and retain rollback.
- Oscillating feedback: smooth inputs or limit policy changes, but do not hide critical bursts.

## 4. Exercises

1. A peak is 20,000/s and illustrative headroom is 25%. Calculate the proposed limit.
2. Why does demand alone not prove capacity?
3. What should happen if metric collection fails?
4. What is the distinction between RLC and GRL?
5. Candidate limit 10,000/s and demand 12,000/s: estimate the drop ratio.
6. How does shadow mode reduce risk?

## 5. Answers

1. 25,000/s before other validation.
2. Demand may exceed the processing rate the service can safely sustain.
3. Use a validated fallback or last known reasonable policy and signal degraded data quality.
4. The controller recommends configurations; the limiter enforces them.
5. Approximately 16.7% using the conceptual Day 013 ratio.
6. It lets teams inspect proposed behavior without changing production admissions, but is not alone sufficient for a safe rollout.

## 6. Interviews

- **How would you automate per-service rate limits?** Collect trustworthy demand and capacity signals, choose a policy, validate it, shadow-test, roll out gradually and observe results.
- **Why separate calculation from enforcement?** Calculation can evolve independently of a latency-sensitive request path.
- **How do you prevent automation from creating an outage?** Bound policy changes, detect missing or suspect input, preserve safe fallback, limit blast radius and monitor outcomes.
