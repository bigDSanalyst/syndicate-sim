---
aliases: ["Learning Quantum Boltzmann Machines from Certified Phase-Estimation Gibbs Samplers"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.30513"
url: "http://arxiv.org/abs/2612.30513v1"
published: "2026-12-18T11:03:17Z"
ingested: "2026-12-22T13:26:10Z"
authors:
  - "Kourosh Mirsohi"
---

# Learning Quantum Boltzmann Machines from Certified Phase-Estimation Gibbs Samplers

## Abstract

> Training a fully visible quantum Boltzmann machine (QBM) whose Hamiltonian is linear in its
> parameters requires Gibbs-state expectation values at each gradient step. Finite-resolution
> quantum phase estimation (QPE) can bias these values, so sampler design affects both learning
> accuracy and resource cost. We express the accepted state of a windowed QPE sampler as a Gibbs
> state reweighted by an energy-dependent distortion. Its logarithmic spread controls trace
> distance and gradient bias, yielding projected-gradient guarantees with separate optimisation,
> sampler-bias and shot-noise terms. An autocorrelation formulation enables convex window design
> under throughput and far-leakage constraints. Dual bounds and interval arithmetic verify $18$
> windows over a continuous spectral interval and certify $14$ within $25\%$ of the constrained
> minimum log spread. Under explicit kernel conditions, standard decoding has a boundary-induced
> distortion floor; extended decoding reduces this obstruction. In small Ising and transverse-
> field Ising simulations, the tested smooth windows with extended decoding match exact-Gibbs
> training loss to the reported precision. In a four-qubit example, the expected ideal evolution-
> cost bound is within $5\%$ of the trajectory-evaluated cost for the prescribed training budget,
> although the corresponding loss guarantee remains conservative.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

