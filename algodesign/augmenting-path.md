---
noteId: 1776653112019
tags:
  - 'maxflowmincut'
---

# What is an augmenting path?

---

An **augmenting path** is any $s \to t$ path found in the **residual graph** $G_f$ — not the original graph $G$.

It can use:
- **Forward edges** $(u \to v)$: push more flow along an existing edge
- **Backward edges** $(v \to u)$: cancel some previously committed flow

Following a backward edge doesn't add real $v \to u$ flow — it reduces $f(u,v)$ to reroute flow elsewhere.
