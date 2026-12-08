---
aliases: ["Engineering Determinism in Quantum Zeno Photonic Gates"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.10262"
url: "http://arxiv.org/abs/2612.10262v1"
published: "2026-12-07T03:26:34Z"
ingested: "2026-12-08T17:37:11Z"
authors:
  - "Chitra Madhavi Vadlamani"
  - "Daniel Lopez"
  - "Yuping Huang"
---

# Engineering Determinism in Quantum Zeno Photonic Gates

## Abstract

> Scalable photonic quantum computing requires deterministic logic operations between single
> photons, because only such operations can be scaled into reliable quantum algorithms without
> heralding or post-selection. A controlled-phase gate based on quantum Zeno blockade in a
> $χ^{(2)}$ microresonator has been proposed as a promising route, but its operation is highly
> sensitive to the input photons: depending on their temporal shapes, widths, and relative delay,
> the same device either switches the signal cleanly or leaves the two photons entangled in their
> temporal modes, and clean switching occupies only a small region of the parameter space. We call
> the gate deterministic when it needs no heralding or post-selection and leaves no such temporal
> entanglement. Here we turn this sensitivity into a design problem. We introduce a design
> algorithm that takes the parameters of a resonator as input and returns the input pulse profiles
> that make the gate deterministic. The algorithm trains a machine-learning surrogate on exact
> two-photon simulations and refines it by active learning, adding simulations where the model
> predicts high scores or is uncertain. The surrogate then screens the full parameter space in
> seconds, and every candidate it proposes is verified, ranked, and checked for convergence with
> the exact simulator. The search needs 23 times fewer exact simulations and 30 times less
> computation than exhaustive simulation. Applied to a lithium niobate microring, the algorithm
> finds that, within a library of eleven pulse shapes, an exponentially rising pump matched to the
> time-reversed cavity decay is the best choice, and that the remaining pulse parameters follow
> simple rules set by the cavity lifetimes. Because the algorithm needs only the device parameters
> as input, it can be applied to other resonators and other blockade-based gates by retraining the
> surrogate.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

