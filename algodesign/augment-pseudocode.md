---
noteId: 1776653111974
tags:
  - 'maxflowmincut'
---

# What is the pseudocode for the Augment function?

---

## Augment($f$, $P$)

$b \leftarrow$ bottleneck$(P, f)$

**foreach** $e = (u, v) \in P$:

$\quad$ **if** $e$ is a forward edge: $f(e) \leftarrow f(e) + b$

$\quad$ **else** ($e$ is a backward edge): $f(e) \leftarrow f(e) - b$

**return** $f$
