---
tags:
  - maxflowmincut
noteId: 1776891210818
---

Prove the $\Leftarrow$ direction of baseball elimination: max flow saturates all source edges implies $s$ not eliminated

---

An **integral** max flow saturating source edges assigns every game to a winner (flow from game node to team node).

The capacity $w^* - w_x$ on team $\to t'$ edges guarantees **no team exceeds $w^*$ wins**.
