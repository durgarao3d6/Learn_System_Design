# Stories — Day 023

Poll: Does a failed heartbeat prove the primary is dead? Yes / No

Quiz: What prevents a stale writer accepting authoritative updates? A) More replicas B) Fencing C) Longer cache TTL. Answer: B.

Prediction: B is promoted but A returns with divergent history. Answer: keep A fenced, reconcile and rewind or rebuild as a standby.
