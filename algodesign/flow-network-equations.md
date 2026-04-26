---
noteId: 1776653112069
tags:
  - 'maxflowmincut'
---

# What are the two constraints that define a valid flow on a network?

---

**1. Capacity constraint** — flow on each edge cannot exceed its capacity or go negative:

$$0 \leq f(u, v) \leq c(u, v) \quad \forall \text{ edges } (u,v)$$

**2. Flow conservation** — for every internal node $v$ (i.e. $v \neq s, t$), flow in equals flow out:

$$\sum_{u} f(u, v) = \sum_{w} f(v, w)$$
