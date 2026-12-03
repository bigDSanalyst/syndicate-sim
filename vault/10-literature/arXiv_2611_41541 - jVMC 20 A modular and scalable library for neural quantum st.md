---
aliases: ["jVMC 2.0: A modular and scalable library for neural quantum states"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2611.41541"
url: "http://arxiv.org/abs/2611.41541v1"
published: "2026-11-30T16:23:03Z"
ingested: "2026-12-03T06:08:54Z"
authors:
  - "Massimo Solinas"
  - "Sven Benjamin Kožić"
  - "Wladislaw Krinitsin"
  - "Jonas B. Rigo"
  - "Noe Salmeron"
  - "Markus Schmitt"
---

# jVMC 2.0: A modular and scalable library for neural quantum states

## Abstract

> We present jVMC 2.0, the second generation of the JAX-based jVMC library for variational Monte
> Carlo with neural quantum states. This new version was rebuilt from the ground up for large-
> scale simulations: samples, network evaluations and Jacobian products are sharded across
> multiple GPUs and nodes, and memory-efficient distributed linear algebra allows models with
> large numbers of parameters. A modular design around networks, samplers, operators, objective
> functions, solvers, time integrators and optimizers makes the library easy to extend, and it now
> supports continuous-space systems, fermions, symmetry projections, autoregressive and
> transformer architectures, and mixed-precision arithmetic. After benchmarking its scaling across
> devices, we showcase exemplary applications: ground states of the frustrated $J_1$--$J_2$ model
> with mixed precision and of electrons in a two-dimensional quantum dot, and quench dynamics in
> the two-dimensional transverse-field Ising model on lattices of up to $10\times10$ sites.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

