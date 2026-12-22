---
aliases: ["Quantum Algorithms for Risk-Sensitive Bandits: Matching Upper and Lower Bounds for Quantum CVaR Estimation"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.30689"
url: "http://arxiv.org/abs/2612.30689v1"
published: "2026-12-18T13:11:17Z"
ingested: "2026-12-22T13:26:10Z"
authors:
  - "Vidur Jannapureddy"
  - "Huan-Hsin Tseng"
---

# Quantum Algorithms for Risk-Sensitive Bandits: Matching Upper and Lower Bounds for Quantum CVaR Estimation

## Abstract

> Multi-armed bandit algorithms decide which option to try next when each choice both yields an
> outcome and reveals information. Standard methods rank options by average reward, but finance,
> medicine, and safety-critical control care about lower-tail performance, average performance in
> the worst $α$ fraction of cases, formalized by the conditional value-at-risk. Quantum algorithms
> accelerate average-reward bandits, and risk-sensitive bandit theory is well developed
> classically, but the intersection has been empty. We give the first quantum algorithms for risk-
> sensitive bandits, with matching lower bounds. Our core primitive estimates conditional value-
> at-risk using quadratically fewer oracle queries than the analyzed classical sampling baseline,
> and an amplitude-aware refinement adds a further square-root advantage in the tail level by
> exploiting the fact that the estimated quantity is intrinsically small deep in the tail.
> Building on it we obtain best-arm identification that improves quadratically in the arm gap, a
> coherent variant whose query complexity matches our worst-case lower bound up to logarithmic
> factors, and regret with no polynomial gap dependence, with high probability and in expectation.
> Adversary-method lower bounds show the estimator is optimal in both parameters.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

