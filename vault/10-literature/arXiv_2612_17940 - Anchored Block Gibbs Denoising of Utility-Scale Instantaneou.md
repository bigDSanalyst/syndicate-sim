---
aliases: ["Anchored Block Gibbs Denoising of Utility-Scale Instantaneous Quantum Polynomial Circuits"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.17940"
url: "http://arxiv.org/abs/2612.17940v1"
published: "2026-12-11T03:51:39Z"
ingested: "2026-12-15T00:24:54Z"
authors:
  - "Gennaro De Luca"
---

# Anchored Block Gibbs Denoising of Utility-Scale Instantaneous Quantum Polynomial Circuits

## Abstract

> Classically trained Instantaneous Quantum Polynomial (IQP) Quantum Circuit Born Machines (QCBMs)
> are scalable to large qubit counts during training, but hardware noise corrupts sampled
> bitstrings on noisy quantum processors, with standard expectation value and readout noise
> mitigators failing to effectively recover clean multi-qubit samples. This work introduces
> Anchored Block Gibbs (ABG) denoising, a training-free post-processing methodology that projects
> noisy Quantum Processing Unit (QPU) bitstrings onto a block factorized Boltzmann distribution
> while matching classically tractable IQP moments. For block size $|b|$, exact $2^{|b|}$ intra-
> block marginalization is performed to accelerate Markov Chain Monte Carlo (MCMC) mixing, while a
> closed-form least squares depolarizing estimator ($\hatα_{\mathrm{LS}}$) adaptively anchors the
> surrogate to empirical QPU block marginals. Experiments were run on ibm_fez, scaling from $25$
> to $150$ qubits and up to $1320$ $CZ$ gates, achieving up to $4.3\times$ lower $6$-qubit
> marginal total variation distance (TVD), up to $8\times$ faster block sampling runtime, and up
> to $117\times$ lower $\mathrm{MMD}^2$ on trained IQP QCBMs.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

