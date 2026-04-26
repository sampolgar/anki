---
noteId: 1776653112244
tags:
  - 'maxflowmincut'
---

# What are the 3 properties of a residual graph $G_f$ from flow graph $G$?

---

1. **Vertex equality** — $G_f$ has the same nodes as $G$
2. **Forward edge** $(u \to v)$: capacity $c - f$; exists when $f < c$
3. **Backward edge** $(v \to u)$: capacity $f$; exists when $f > 0$

Note that $G_f$ denotes residual graph w.r.t. $f$

