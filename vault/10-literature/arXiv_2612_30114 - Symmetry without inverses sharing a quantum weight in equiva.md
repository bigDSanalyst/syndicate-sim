---
aliases: ["Symmetry without inverses: sharing a quantum weight in equivariant quantum neural networks"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.30114"
url: "http://arxiv.org/abs/2612.30114v1"
published: "2026-12-18T06:08:31Z"
ingested: "2026-12-22T13:26:10Z"
authors:
  - "Quoc Chuong Nguyen"
---

# Symmetry without inverses: sharing a quantum weight in equivariant quantum neural networks

## Abstract

> Weight sharing and equivariance organize many neural networks: one set of parameters is reused
> at many places, and each layer commutes with a symmetry of the task. We study both principles
> when the shared weight is a quantum state available in a single copy and the symmetry is
> dephasing, which has no inverse. First, reuse makes a quantum weight classical: for devices with
> arbitrary quantum memory that receive their inputs one after the other, the best error over many
> uses converges to the distance from layers that measure the weight once and keep only the
> outcome. For symmetries given by compact groups, respecting the symmetry adds no cost at any
> number of uses. Dephasing behaves differently. We construct layers, one for every odd prime $p$,
> that can be shared without error at every use, whereas every device that respects dephasing
> covariance at each use, jointly with the rest of the device, has an average error of at least
> $1-β_p-1/\sqrt n$ after $n$ uses, where $β_p\to0$. This bound is positive after a few uses and
> also holds for the worst-case error. The obstruction is that averaging, which makes group
> symmetries free, fails for dephasing: the best average that keeps populations and damps all
> coherences equally retains a fraction $1/(d-1)$ of them. The lost part lies entirely in
> coherences of the output. The principal quantitative bounds and the main separation statements
> are formally verified in the proof assistant Lean.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

