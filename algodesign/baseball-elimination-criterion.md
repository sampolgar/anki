---
tags:
  - maxflowmincut
noteId: 1776891210665
---

What is the elimination criterion for baseball elimination in terms of max flow?

---

Team $s$ is **NOT eliminated** iff the max flow **saturates all source edges**:

$$\text{max flow} = \sum_{x, y \neq s} r_{xy}$$

If max flow is less, some games can't be assigned without a team exceeding $w^*$ wins → $s$ is eliminated.
