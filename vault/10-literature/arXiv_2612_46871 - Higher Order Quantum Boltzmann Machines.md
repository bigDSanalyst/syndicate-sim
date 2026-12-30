---
aliases: ["Higher Order Quantum Boltzmann Machines"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.46871"
url: "http://arxiv.org/abs/2612.46871v1"
published: "2026-12-29T16:12:31Z"
ingested: "2026-12-30T13:38:00Z"
authors:
  - "Mark Seebode"
  - "Shivang Arora"
  - "Claudia Linnhoff-Popien"
  - "David Bucher"
  - "Jonas Stein"
---

# Higher Order Quantum Boltzmann Machines

## Abstract

> Quantum Boltzmann Machines (QBMs) generalize classical energy-based models by replacing
> classical energy functions with parameterized quantum Hamiltonians. Existing QBM approaches
> commonly increase expressivity by adding hidden units, but this directly increases the required
> number of qubits and is therefore challenging for early fault-tolerant quantum computing
> architectures. Early work on classical Boltzmann machines by Sejnowski suggested an alternative
> route, showing that higher-order interactions could enable significantly faster learning of
> internal representations than conventional second-order models. Despite this potential, higher-
> order models have remained comparatively underexplored, partly because of the difficulties
> associated with their training. Motivated by advances in QBMs and the Generalized Quantum
> Eigenvalue Transformation (GQET), we therefore investigate how the analogous extension to
> higher-order interaction terms affects the performance of quantum models. We refer to the
> resulting model class as Higher-Order Quantum Boltzmann Machines (HOQBMs). We study this model-
> level extension in supervised classification tasks and discuss GQET as a potential algorithm for
> Gibbs-state preparation. Using a particularly efficient classical simulation of the target
> function implemented by GQET, we compare models incorporating third-order interactions with
> conventional second-order models on a synthetic dataset and the UCI Cleveland Heart Disease
> dataset. Our results show that higher-order interactions can reduce the number of training
> epochs while preserving strong expressiveness and nonlinear decision-making capabilities with
> fewer units and, consequently, fewer qubits.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

