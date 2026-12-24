---
aliases: ["Programmable quantum alternating minimization circuits for multiple learning objectives"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.36330"
url: "http://arxiv.org/abs/2612.36330v1"
published: "2026-12-22T05:43:05Z"
ingested: "2026-12-24T13:11:30Z"
authors:
  - "Jiaye Li"
  - "Hang Xu"
  - "Jinjing Shi"
  - "Shichao Zhang"
---

# Programmable quantum alternating minimization circuits for multiple learning objectives

## Abstract

> Optimization algorithms underpin the efficiency and scalability of machine learning by
> translating learning objectives into parameter updates. However, quantum optimization across
> objectives requires programmable selection, reusable updates and coherent training. Here we
> introduce programmable dual-block quantum alternating minimization, using an objective register
> to select losses and regularizers and numerical descriptors to drive shared conditional updates
> across compatible objectives. Reversible finite-precision updates and uncomputation enable
> coherent prediction without intermediate measurements or classical feedback. Circuit simulations
> show that adding a ninth rating loss within fixed descriptor slots requires 36 additional native
> logical gates for both one and four update rounds. For eight losses and four rounds on an $8
> \times 8$ matrix, circuit sharing reduces gate counts by 83.7% relative to independent objective
> branches. Simulated interference confirms correct phase marking and workspace cleanup. For the
> considered rational penalty family, nine binary fractional bits suffice to preserve exact
> conditional updates, while circuit simulations characterize resource requirements across
> numerical precisions and objective capacities.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

