---
noteId: 1776653112170
tags:
  - 'maxflowmincut'
---

# What is the pseudocode for Ford-Fulkerson?

---

## Ford-Fulkerson($G$, $s$, $t$)

$\forall e \in E$: $f(e) \leftarrow 0$

$G_f \leftarrow$ residual graph

**while** there exists augmenting path $P$ in $G_f$:

$\quad f \leftarrow$ Augment$(f, P)$

$\quad$ update $G_f$

**return** $f$
