---
noteId: 1776653112145
tags:
  - 'maxflowmincut'
---

# What are the steps of one Ford-Fulkerson iteration?

---

Repeat until no $s \to t$ path exists in $G_f$:

1. Build residual graph $G_f$ from current flow $f$
2. BFS on $G_f$ to find any $s \to t$ path $P$  — if none, **stop**
3. Compute bottleneck $b = \min$ residual capacity along $P$
4. Update $f$: increase by $b$ on forward edges, decrease by $b$ on backward edges

Start with the **zero flow** — $f(e) = 0$ on every edge.
