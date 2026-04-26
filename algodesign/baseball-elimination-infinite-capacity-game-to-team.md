---
tags:
  - maxflowmincut
noteId: 1776891210763
---

Why are the edges from game nodes to team nodes infinite capacity in baseball elimination?

---

The game node $(x, y)$ must distribute all $r_{xy}$ games between $x$ and $y$ with **no restriction on the split** — any outcome is allowed.

The actual constraint is at the **team-to-sink** edges ($w^* - w_x$).
