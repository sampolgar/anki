---
tags:
  - maxflowmincut
noteId: 1776891210996
---

Prove the $\geq$ direction of bipartite matching: integral max flow of value $k$ implies matching of size $k$

---

Edges from $L$ to $R$ with $f(e) = 1$ form a matching:
- Capacity constraints on $s \to L$ and $R \to t$ edges ensure each node has **at most one matched edge**
- Matching size equals $k$ by the **Flow Value Lemma**
