---
noteId: 1776653112194
tags:
  - 'maxflowmincut'
---

# What is the maximum flow problem?

---

Given a directed graph $G$ with:
- a **source** $s$ and **sink** $t$
- a **capacity** $c(u,v)$ on each edge

Find a flow $f$ that **maximises** $|f|$ — the total units sent from $s$ to $t$ — while satisfying:

1. **Capacity**: $0 \leq f(u,v) \leq c(u,v)$ on every edge
2. **Conservation**: flow in = flow out at every node except $s$ and $t$
