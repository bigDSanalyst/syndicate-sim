---
aliases: ["Generative Ising Models on a Quantum Annealer"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2611.37899"
url: "http://arxiv.org/abs/2611.37899v1"
published: "2026-11-27T18:44:42Z"
ingested: "2026-11-30T18:16:48Z"
authors:
  - "Nicolas Armando Cabrera Carpio"
  - "Tiago de Souza Farias"
  - "Gabriel P. L. M. Fernandes"
  - "Antonio Paes"
  - "Celso Jorge Villas-Boas"
---

# Generative Ising Models on a Quantum Annealer

## Abstract

> We distill a configuration-dependent generative energy into an Ising model with fixed pairwise
> couplings for a quantum annealer. The student contains auxiliary spins whose Boltzmann weights
> can be summed exactly to obtain a visible free energy. We fit this score to the frozen
> HyperIsing teacher's energy differences within each class, centered energies, and class
> probabilities. The visible score supports classification and restoration of MNIST images, and
> samples from the joint Ising Hamiltonian decode to images conditioned on a requested digit.
> Across three distilled students, 100 updates using hardware samples increased mean conditional
> accuracy on the device from 64.39% to 85.08% and macro recall in classifier feature space from
> 19.62% to 40.47%. The same refined weights had lower conditional accuracy than the unrefined
> weights when sampled by simulated quantum annealing on the logical graph. Each evaluation
> sampler achieved its highest recall when its own samples were used for refinement. These
> comparisons identify gains that depend on the pairing of refinement and evaluation samplers.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

