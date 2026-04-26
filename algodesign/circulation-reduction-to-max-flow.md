---
tags:
  - maxflowmincutapplications
noteId: 1777150888465
---

How do you reduce the circulation-with-demands problem to max flow? State the construction and the saturation correctness condition.

---

**Construction.** Add super-source $s^*$ and super-sink $t^*$:
- For each supply node ($d(v) < 0$): add edge $(s^*, v)$ with capacity $-d(v)$
- For each demand node ($d(v) > 0$): add edge $(v, t^*)$ with capacity $d(v)$

Let $D = \sum_{d(v)>0} d(v)$ (total demand).

**Saturation condition.** $G$ has a feasible circulation if and only if the max flow in $G'$ has value exactly $D$ — i.e., every edge out of $s^*$ and every edge into $t^*$ is **saturated**.
