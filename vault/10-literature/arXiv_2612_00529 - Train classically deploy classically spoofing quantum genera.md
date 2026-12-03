---
aliases: ["Train classically, deploy classically: spoofing quantum generative modeling?"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.00529"
url: "http://arxiv.org/abs/2612.00529v1"
published: "2026-11-30T23:18:07Z"
ingested: "2026-12-03T06:08:54Z"
authors:
  - "Giulio Crognaletti"
  - "Joachim Favre"
  - "Mattia Robbiano"
  - "Cenk Tüysüz"
  - "Mario Herrero-Gonzalez"
  - "Manuel S. Rudolph"
  - "Ricard Puig"
  - "Zoltán Zimborás"
  - "Zoë Holmes"
---

# Train classically, deploy classically: spoofing quantum generative modeling?

## Abstract

> "Train classically, deploy quantumly" generative modeling promises the best of both worlds by
> combining efficient classical training at scale with classically hard quantum sampling. Recent
> works have reported large, classically trained quantum generative models while arguing that
> quantum hardware is still needed to sample from them. Here we develop classical samplers to
> spoof these models. We produce approximate samples from a trained 784-qubit IQP circuit, and 805
> mode Boson sampler, with small estimated maximum mean discrepancy (MMD). Moreover, our sampler
> produces convincing images from data moments but poorer ones from trained-circuit moments,
> hinting that the training of the quantum models may not have succeeded. Our practical
> implementation is supported by a formal classical sampling algorithm with polynomial time
> guarantees in terms of the MMD. By contrast, we show that for generalized losses targeting
> selected moments, even low-order ones, sampling from a distribution that reproduces these
> moments can be computationally hard under standard complexity-theoretic assumptions. We conclude
> by discussing the prospects for quantum advantage left by our results and highlighting questions
> of generalization for future work.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

