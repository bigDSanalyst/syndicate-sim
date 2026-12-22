---
aliases: ["The One and the Many: Polynomial-Time Shadow Tomography"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.32995"
url: "http://arxiv.org/abs/2612.32995v1"
published: "2026-12-20T08:05:49Z"
ingested: "2026-12-22T13:26:10Z"
authors:
  - "Dantong Li"
---

# The One and the Many: Polynomial-Time Shadow Tomography

## Abstract

> Shadow tomography asks us to estimate the means of $M$ given observables on an unknown $n$-qubit
> state. Our polynomial-time algorithms estimate all $M$ observable means to additive error
> $\varepsilon$ with probability at least $2/3$. For arbitrary Pauli lists we use
> $O(\varepsilon^{-4}\log^2 M)$ samples, at most two copies at a time, and $2n$ qubits including
> workspace. For general observables given by circuits we improve the polynomial-time sample bound
> from $O(\varepsilon^{-2}\sqrt M)$ to $O(\varepsilon^{-2}\log^5 M)$ in batches of
> $O(\varepsilon^{-2}\log^4 M)$. At fixed accuracy and polylogarithmic sample complexity, our
> worst-case batch sizes are optimal for Paulis and optimal up to logarithmic factors in general.
> Both algorithms exploit the uncertainty principle. The incompatibility that obstructs
> simultaneous measurement also constrains how the observable means can move. Our measurement is
> gentle in one direction. As we weakly measure the list, we protect the expectation of a single
> squared loss chosen by online learning from earlier readings. This limits the average squared
> drift across the list. To catch individual errors the average can still hide, we use Bell
> comparisons for Paulis and threshold tests for general observables. We apply both algorithms to
> gradient estimation in ADAPT-VQE.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

