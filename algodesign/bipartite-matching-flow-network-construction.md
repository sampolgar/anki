---
tags:
  - maxflowmincut
noteId: 1776891210941
---

How do you construct the flow network $G'$ for bipartite matching?

---

1. Add source $s$ with **unit-capacity edges** to every node in $L$
2. Direct all original edges from $L \to R$ with **unit capacity**
3. Add **unit-capacity edges** from every node in $R$ to sink $t$
