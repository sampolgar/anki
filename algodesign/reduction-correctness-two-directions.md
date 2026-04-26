---
tags:
  - maxflowmincut
noteId: 1776891211944
---

What are the two directions you must prove for correctness of a reduction to max flow?

---

**Direction 1 ($\geq$):** Translate a max flow into a valid solution for $X$
- Use flow constraints to show feasibility
- Use Flow Value Lemma to bound solution size

**Direction 2 ($\leq$):** Translate an optimal solution for $X$ into a valid flow
- Use problem constraints to verify flow constraints
- Use solution size to lower-bound flow value
