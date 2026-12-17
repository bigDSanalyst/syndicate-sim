---
aliases: ["Trained IQP Born machines are classically sampleable at their training precision"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.25784"
url: "http://arxiv.org/abs/2612.25784v1"
published: "2026-12-16T02:50:42Z"
ingested: "2026-12-17T12:18:46Z"
authors:
  - "Jian Xu"
  - "Chao Li"
  - "Delu Zeng"
  - "Qibin Zhao"
---

# Trained IQP Born machines are classically sampleable at their training precision

## Abstract

> Classically trained, quantum deployed generative models built on instantaneous quantum
> polynomial (IQP) circuits now reach a thousand qubits, on the premise that quantum hardware is
> needed to sample from the trained circuit. For circuits with one- and two-body gates we give a
> closed-form classical sampler that reads only the trained parameters and needs neither data nor
> training. It matches every parity moment up to $4\sum_{i<j\in S}θ_{ij}^2$, and for dense
> couplings of order $n^{-1/2}$, the regime trained models occupy, its kernel discrepancy decays
> as $n^{-2}$, with an exact prefactor for random couplings. Every marginal on $k$ qubits agrees
> with the circuit's in total variation up to $O(k^2/n)$, so every training objective that is
> Lipschitz in few-qubit marginals is reproduced, while a global parity can tell the two apart. On
> four public models with 484 to 1000 qubits it reaches MMD$^2$ between $10^{-7}$ and
> $4\times10^{-6}$.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

