---
aliases: ["Performant Generative AI with Quantum Priors"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.15807"
url: "http://arxiv.org/abs/2612.15807v1"
published: "2026-12-09T21:26:43Z"
ingested: "2026-12-11T22:49:13Z"
authors:
  - "Ian Lu"
  - "J. Quetzalcóatl Toledo-Marín"
  - "Vladimir Vargas-Calderón"
  - "Anahita Mansouri Bigvand"
  - "Jack Raymond"
  - "Mahdieh Malekian"
  - "Pau Farré"
  - "Steve Sidhu"
  - "Geoffrey Fox"
  - "Karsten Kreis"
  - "Rishit Sheth"
  - "Firas Hamze"
  - "Kevin Chern"
  - "Mohammad Amin"
---

# Performant Generative AI with Quantum Priors

## Abstract

> Quantum systems can represent complex, multimodal probability distributions, making them
> promising candidates for use as priors in generative models. Among current quantum computing
> platforms, quantum annealing processors are particularly attractive for their large scale and
> demonstrated access to spin-glass distributions that are hard to reproduce classically. Here we
> use these distributions as a generative resource within an image autoencoder and demonstrate
> competitive performance. The priors are prepared over a wide range of annealing times on a
> 4096-qubit subgraph of an Advantage2 quantum annealer. Incorporating such a large-scale, non-
> Boltzmann prior into an advanced generative framework required several technical innovations,
> including Hamiltonian-informed bridges, distribution matching across mixed continuous and
> discrete spaces, and a projected discriminator. Our model achieves considerably lower Fréchet
> Inception Distance (FID) than a Bernoulli-prior baseline and is competitive with the state-of-
> the-art across multiple image datasets. For the studied priors, performance is best at annealing
> times where coherent evolution dominates the generation of critical correlations, so the quantum
> prior behaves more like a Born machine than a Boltzmann machine. To explain this, we introduce
> the correlation capacity, a spectral measure of the structure and effective dimensionality of
> the correlations available for encoding information, and show that it captures the observed
> behavior of FID vs annealing time.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

