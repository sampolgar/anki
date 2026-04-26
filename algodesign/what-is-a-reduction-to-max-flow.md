---
tags:
  - maxflowmincut
noteId: 1776891212149
---

What is a reduction from problem X to max flow?

---

1. Translate instance $I$ of $X$ into a flow network $G(I)$
2. Run a max flow algorithm on $G(I)$
3. Translate the max flow solution back into a solution for $I$
