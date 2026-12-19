# Reel — Day 021

45–60 seconds. Conversational narrator voiceover; no invented speech for Krishna.

### 0–3s

Voiceover: Two transfers. Neither can finish. Why?

On-screen text: Two transactions stuck

Visual: Cover

### 3–12s

Voiceover: Arjun locks each sender first. T1 gets A, T2 gets B.

On-screen text: T1 holds A; T2 holds B

Visual: Opposite order

### 12–23s

Voiceover: T1 wants B. T2 wants A. Krishna helps Arjun trace the dependency: it's a cycle.

On-screen text: Deadlock

Visual: Mentor then wait-for graph

### 23–35s

Voiceover: PostgreSQL breaks the cycle by aborting a participant and releasing its locks.

On-screen text: Rollback victim

Visual: Recovery flow

### 35–48s

Voiceover: Arjun changes both paths to lock A before B. One waits; the other can finish. Safe retries have limits.

On-screen text: Consistent ordering

Visual: Revised flow

### 48–57s

Voiceover: If three transactions form a circular wait, what would you call it?

On-screen text: Can you spot the cycle?

Visual: Audience question

