---
aliases: ["Self-tuning Evolutionary Search in Quantum Circuits for Classification and Continuous Control"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.02645"
url: "http://arxiv.org/abs/2612.02645v1"
published: "2026-12-01T19:22:07Z"
ingested: "2026-12-03T06:08:54Z"
authors:
  - "Devroop Kar"
  - "Ryan Vogt"
  - "Travis Desell"
---

# Self-tuning Evolutionary Search in Quantum Circuits for Classification and Continuous Control

## Abstract

> Evolutionary quantum architecture search can discover compact variational circuits, but its
> performance depends on how circuits are trained and how crossover and mutation generate new
> candidates. We extend simplex hyperparameter optimization (SHO) in EXAQC to evolve the settings
> that govern quantum circuit search alongside the circuits and their training hyperparameters. In
> island populations, SHO uses settings from donor genomes to propose crossover rates, mutation
> counts, and selection weights for eight mutation operators. Each proposal governs how the next
> circuit is generated. Drawing donors from the target island allows different operator settings
> to be explored in parallel. We evaluate SHO on four UCI classification datasets and five
> reinforcement learning environments. In classification, after 2,000 genome evaluations, SHO
> reduces mean final loss by 20% on Iris and 48% on Wine relative to fixed island settings. In
> reinforcement learning, after 10,000 evaluations, CartPole reaches a return of 500 in every run,
> and Walker2d achieves a mean weighted return of $1069 \pm 294$ across island topologies.
> Learning rates change most consistently across tasks, while crossover and mutation settings
> generally stay near their initial values. The results show which settings change when SHO uses
> fitness to guide updates and how islands can adapt the rules they use to generate new circuits.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

