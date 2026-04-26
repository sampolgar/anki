---
tags:
  - maxflowmincut
noteId: 1776891211515
---

Outline the proof of the backward direction ($\Leftarrow$) of Hall's Theorem

---

By **contrapositive**: suppose no perfect matching exists.

1. Run max flow on $G'$; max flow $< n$
2. Take a min cut $(A, B)$ with $\text{cap}(A, B) < n$
3. Define $L_A = L \cap A$
4. Show $N(L_A)$ can be moved into $A$ without increasing capacity
5. Then $\text{cap}(A, B) = |L_B| + |N(L_A)|$
6. So $n > (n - |L_A|) + |N(L_A)|$, giving $|N(L_A)| < |L_A|$

Hall's condition is violated.
