---
aliases: ["Dual-branch Neural Quantum States"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.49803"
url: "http://arxiv.org/abs/2612.49803v1"
published: "2026-12-31T05:07:16Z"
ingested: "2027-01-01T14:27:39Z"
authors:
  - "Wenli Duan"
  - "Lu Zhong"
  - "Lei Wang"
  - "Pan Zhang"
  - "Ying Tang"
---

# Dual-branch Neural Quantum States

## Abstract

> Neural quantum states (NQS) provide a powerful framework for quantum many-body systems.
> Conventional NQS naturally incorporate physical symmetries but rely on costly Markov chain Monte
> Carlo sampling, whereas autoregressive models allow efficient ancestral sampling but face a
> fundamental tension between sequential generation and physical symmetries. Here, we introduce
> DuoNQS, a new framework that reconciles these two as dual branches of a single network, serving
> as both a symmetry-preserving wave function and an autoregressive sampler. This unification
> enables highly efficient ancestral sampling without sacrificing accuracy. For the spin-$1/2$
> square-lattice $J_1$-$J_2$ Heisenberg model on periodic lattices at $J_2/J_1=0.5$, DuoNQS can
> simulate $20\times20$ sites on a single GPU and reach at least a 14.77-fold speedup over the
> best baseline per variational step. Finite-size scaling shows suppressed magnetic and valence-
> bond orders with an algebraic decay of spin correlations, implying a gapless quantum spin
> liquid. Through symmetry-preserving autoregressive modeling, DuoNQS opens new avenues for
> exploring large-scale quantum many-body systems.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

