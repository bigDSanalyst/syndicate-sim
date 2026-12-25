---
aliases: ["Dual-Interaction Wave Dynamics: Phase-Coherent Interference and Dissipative Integration in Computational Wave Systems"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.40287"
url: "http://arxiv.org/abs/2612.40287v1"
published: "2026-12-24T04:18:56Z"
ingested: "2026-12-25T13:00:03Z"
authors:
  - "Byunggu Yu"
---

# Dual-Interaction Wave Dynamics: Phase-Coherent Interference and Dissipative Integration in Computational Wave Systems

## Abstract

> Simulating driven-dissipative wave systems and modeling asynchronous continuous-time sequences
> share a core computational challenge. Both tasks must preserve phase-coherent relational
> interactions across distributed modes. At the same time, they must integrate external forcing
> across irregular temporal intervals ($Δt_n$). Unfortunately, existing methods suffer from major
> conceptual limitations. Standard numerical integrators incur step-size stiffness or operator-
> splitting errors across coarse irregular intervals. Heuristic neural sequence layers conflate
> oscillatory phase mixing with dissipative amplitude decay. In this paper, we attack these
> limitations by introducing Dual-Interaction Wave Dynamics (DIWD). The guiding idea is to
> decouple wave evolution into two complementary operators: (1) an internal phase-coherent
> interference operator (PadongInterference), motivated by unitary superposition, that modulates
> modal squared-modulus intensities across coupled sub-waves without collapsing wave amplitudes;
> and (2) an external continuous-time integration operator (DAWINLinear) based on exact zero-
> order-hold (ZOH) propagation under a non-Hermitian effective generator. We establish exact norm-
> preservation conditions for the interference kernel. We also prove sampling-independent spectral
> boundedness and perturbation contraction for the exact ZOH recurrence, and formalize its
> correspondence to driven conditional non-Hermitian wave equations. Numerical experiments across
> a 32-mode stiff linear lattice and an independent spatially coupled nonlinear wave lattice with
> heterogeneous damping demonstrate stable exact propagation for the specified linear dynamics and
> lower prediction error than classical Strang operator splitting and complex-valued recurrent
> baselines.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

