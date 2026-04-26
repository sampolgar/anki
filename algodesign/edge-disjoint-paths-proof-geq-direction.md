---
tags:
  - maxflowmincut
noteId: 1776891211142
---

Prove the $\geq$ direction of edge-disjoint paths: integral max flow of value $k$ implies $k$ edge-disjoint paths

---

By **induction**:

1. Follow edges with $f(e) = 1$ from $s$ to $t$ to extract one path
2. Set flow on that path to 0
3. Remaining flow has value $k - 1$
4. By inductive hypothesis, decompose into $k - 1$ edge-disjoint paths

Total: $k$ edge-disjoint paths.
