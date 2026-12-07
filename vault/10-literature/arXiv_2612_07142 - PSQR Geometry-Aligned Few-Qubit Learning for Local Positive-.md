---
aliases: ["PSQR: Geometry-Aligned Few-Qubit Learning for Local Positive-Semidefinite Descriptors"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.07142"
url: "http://arxiv.org/abs/2612.07142v1"
published: "2026-12-04T09:29:20Z"
ingested: "2026-12-07T18:21:58Z"
authors:
  - "Xiao-Ke Wang"
  - "Bo-Yan Zhang"
  - "Ruoting Dou"
  - "Han Jia"
---

# PSQR: Geometry-Aligned Few-Qubit Learning for Local Positive-Semidefinite Descriptors

## Abstract

> Visual trackers rely on repeatable landmarks that remain identifiable across camera motion.
> While a true corner produces strong image gradients along two distinct directions, sensor noise
> on a flat surface can exhibit the same directional balance at much lower amplitude. We introduce
> a hybrid classifier that scores corners and junctions on two qubits from a classically computed
> $2\times2$ structure tensor, without loading pixels into a quantum register. Its positive-
> semidefinite-to-Schmidt quantum representation (PSQR) maps relative principal gradient energies
> to Schmidt probabilities: directional balance equals squared concurrence. Each layer re-uploads
> total gradient energy and directional balance to distinguish strong junctions from weak noise.
> Spectral PSQR suffices for rotation-invariant tasks such as corner scoring and point-cloud
> dimensionality; when orientation or channel identity carries the label, full PSQR preserves the
> eigenbasis through canonical purification. On 15,000 held-out patches from 600 images, Schmidt-
> QPP had the highest mean F1 among five 25-parameter two-qubit architectures. Under Gaussian
> noise, it outperformed FAST and logistic regression in full-image spatial F1. The frozen
> classifier compiled to two CZ gates at depth six. Each of two superconducting processors matched
> the noiseless simulation on all 20 patch classifications, with a mean absolute probability error
> of about 0.011.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

