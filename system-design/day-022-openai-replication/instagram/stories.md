# Stories — Day 022

Poll: Would you add replicas without measuring writer bandwidth? Yes / Measure first

Quiz: Which approach reduces direct writer streams? A) Sharding every query B) Cascading replication C) More API workers. Answer: B; relays forward WAL.

Prediction: A relay fails. Can its readers instantly see new writes? Answer: not through that relay; their state may stop advancing.
