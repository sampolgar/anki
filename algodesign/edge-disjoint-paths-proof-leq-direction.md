---
tags:
  - maxflowmincut
noteId: 1776891211173
---

Prove the $\leq$ direction of edge-disjoint paths: $k$ edge-disjoint paths implies flow of value $k$

---

Set $f(e) = 1$ if $e$ lies on any of the $k$ paths, $f(e) = 0$ otherwise.

- Since paths are edge-disjoint, no edge is used twice → **capacity** ($\leq 1$) holds
- Each path contributes one unit from $s$ to $t$ → **flow value** $= k$
