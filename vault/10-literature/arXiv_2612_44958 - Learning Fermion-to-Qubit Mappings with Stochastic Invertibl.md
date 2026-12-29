---
aliases: ["Learning Fermion-to-Qubit Mappings with Stochastic Invertible Circuits"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.44958"
url: "http://arxiv.org/abs/2612.44958v1"
published: "2026-12-28T14:52:23Z"
ingested: "2026-12-29T14:29:37Z"
authors:
  - "Thilo R. Müller"
  - "Patrick McClure"
  - "Sergii Strelchuk"
---

# Learning Fermion-to-Qubit Mappings with Stochastic Invertible Circuits

## Abstract

> The choice of fermion-to-qubit mapping can substantially affect the resources required to
> simulate a fermionic Hamiltonian on a quantum computer. We formulate mapping design as a
> discrete learning problem in which the encoding is tailored to the Hamiltonian and the
> connectivity of the target device. Starting from a reference encoding, we learn a probability
> distribution over finite-depth controlled-NOT (CNOT) circuits. Every sampled circuit defines an
> exact mapping and preserves the computational-basis representation of occupation-number states.
> Unbiased stochastic gradient estimation allows us to optimize non-differentiable mapping
> objectives, while bit-parallel propagation of Pauli operators enables efficient evaluation of
> large batches of candidate mappings. We benchmark the approach on two-dimensional Fermi-Hubbard
> systems with up to 1,250 fermionic modes and molecular Hamiltonians containing up to 183,029
> Pauli terms. The learned mappings reduce mean Pauli weight by 1.6-9.5% across all investigated
> Hubbard lattice sizes and improve upon the best available reference mapping for six of seven
> molecules in each of two basis sets. Optimizing a connectivity-aware routing objective reduces
> compiled CNOT counts by 9.3-20.6% across the four Hubbard circuit benchmarks on grid and heavy-
> hex layouts. The corresponding changes in two-qubit depth depend on the hardware topology. These
> results demonstrate that gradient-based learning over exact discrete encodings can adapt
> fermion-to-qubit mappings to both Hamiltonian structure and downstream circuit requirements.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

