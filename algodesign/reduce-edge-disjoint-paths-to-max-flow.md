---
tags:
  - maxflowmincut
noteId: 1776891211925
---

How do you reduce edge-disjoint paths to max flow?

---

Assign **unit capacity** to every edge. Run max flow.

The max flow value equals the **maximum number of edge-disjoint $s$-$t$ paths**.
