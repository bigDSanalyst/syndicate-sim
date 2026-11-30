---
aliases: ["How to train quantum models with a single shot per state"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2611.35093"
url: "http://arxiv.org/abs/2611.35093v1"
published: "2026-11-25T19:00:02Z"
ingested: "2026-11-30T18:16:48Z"
authors:
  - "Alessandro Romancino"
  - "Gabriele Lo Monaco"
  - "Salvatore Lorenzo"
  - "Alessandro Ferraro"
  - "Mauro Paternostro"
  - "G. Massimo Palma"
  - "Luca Innocenti"
---

# How to train quantum models with a single shot per state

## Abstract

> Quantum linear regression models, in which features obtained by measuring a fixed quantum device
> are combined through linear classical postprocessing, are a promising class of non-variational
> quantum machine learning protocols. These models are typically trained by least-squares
> regression, an approach recently shown to perform poorly in the undersampled regime. Here, we
> introduce a training method that extracts information from measurement data in a more efficient
> way, avoiding the stochastic ill-conditioning inherent to least squares, while also reducing the
> computational cost. Our method performs well even with a single measurement shot per training
> state and can therefore be run online, updating the weights sequentially as training data stream
> in. Crucially, while least-squares training saturates at a level that is set by the number of
> shots, here, we show that the error continues to improve as more training data are added. We
> also show that the computational cost of training, a major barrier to the scalability of these
> models, can be reduced further by exploiting additional prior information, such as symmetries of
> the training-state ensemble and of the measured observables, similarly to physics-informed
> neural networks.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

