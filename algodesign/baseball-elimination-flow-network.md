---
tags:
  - maxflowmincut
noteId: 1776891210719
---

Describe the flow network for baseball elimination

---

- **Source $s'$** → game node $(x, y)$ with capacity $r_{xy}$, for each pair $x, y \neq s$
- **Game node $(x, y)$** → team nodes $x$ and $y$ with $\infty$ capacity
- **Team node $x$** → **sink $t'$** with capacity $w^* - w_x$
