---
tags:
  - maxflowmincut
noteId: 1776891211015
---

Prove the $\leq$ direction of bipartite matching: matching of size $k$ implies flow of value $k$

---

For each edge $(u, v) \in M$, send one unit along $s \to u \to v \to t$.

- **Conservation** holds because paths are node-disjoint ($M$ is a matching)
- **Capacity** holds because unit capacities aren't exceeded
- Flow value $= k$
