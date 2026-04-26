---
tags:
  - maxflowmincutapplications
noteId: 1777150888409
---

What is a circulation in a network with supplies and demands? State both constraints precisely.

---

A function $f : E \to \mathbb{R}_{\geq 0}$ satisfying, for all $e \in E$ and all $v \in V$:

**Capacity:**
$$0 \leq f(e) \leq c(e)$$

**Conservation with demand:**
$$\sum_{e \text{ into } v} f(e) \;-\; \sum_{e \text{ out of } v} f(e) \;=\; d(v)$$

When $d \equiv 0$ this collapses to ordinary flow conservation. The goal is to decide if a feasible circulation exists.
