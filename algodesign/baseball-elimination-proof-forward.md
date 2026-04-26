---
tags:
  - maxflowmincut
noteId: 1776891210841
---

Prove the $\Rightarrow$ direction of baseball elimination: $s$ not eliminated implies max flow saturates all source edges

---

If valid outcomes exist where $s$ survives, route one unit $s' \to (x, y) \to \text{winner} \to t'$ for each game won.

- **Capacity** on team $\to t'$ edges holds: no team exceeds $w^*$ wins
- All source edges are **saturated** because all games are played
