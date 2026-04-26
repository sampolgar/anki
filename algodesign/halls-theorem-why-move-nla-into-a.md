---
tags:
  - maxflowmincut
noteId: 1776891211577
---

In the Hall's Theorem proof, why can you move $N(L_A)$ into $A$ without increasing cut capacity?

---

Moving a neighbour $v' \in R$ from $B$ into $A$:
- **Adds** one edge $(v', t)$ to the cut
- **Removes** all edges from $L_A$ to $v'$ crossing the cut

Since $v'$ has at least one edge to $L_A$, the net capacity **does not increase**.
