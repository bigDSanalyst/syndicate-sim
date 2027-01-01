---
aliases: ["Evaluating the Contribution of Entangling Gates to Variational Quantum Machine Learning: Controlled Ablations and 145-Qubit Hardware Validation"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.50810"
url: "http://arxiv.org/abs/2612.50810v1"
published: "2026-12-31T16:22:09Z"
ingested: "2027-01-01T14:27:39Z"
authors:
  - "Hussain Billah"
  - "Md Murad Hossain Sarker"
  - "Nasrullah Masud"
  - "Mahmudul Hasan"
---

# Evaluating the Contribution of Entangling Gates to Variational Quantum Machine Learning: Controlled Ablations and 145-Qubit Hardware Validation

## Abstract

> An ablation is only as good as its control. The entangling gates of a variational quantum model
> are usually credited by comparing the full circuit with one whose parameters are all zero, which
> also removes the trainable single-qubit rotations. We train one 145-qubit circuit jointly on 18
> supervised tasks from public datasets and compare it with a control that freezes only the 312
> entangling angles. The circuit uses 156 native couplings of an IBM Heron r2 layout and two
> entangling layers, needs no SWAP gates, and is exactly simulable because each $\langle
> Z_q\rangle$ depends on at most 7 qubits. Against this control the entangling gates are worth
> +0.0108 in mean test score (14 of 18 tasks, sign test $P=0.031$), but the seed-level 95%
> interval (-0.026, +0.047) includes zero, so this is preliminary evidence from three seeds, not
> an established effect. Two earlier findings reverse: the correlation between entanglement
> entropy and per-task gain falls from $ρ=0.858$ to $0.265$ ($P=0.287$), and the entangling gates
> add no fitting capacity, the control fitting the training splits better (0.829 vs 0.816) but
> generalising worse (0.719 vs 0.730). We prove that the two controls realise the same class of
> prediction functions. There is no quantum advantage: random forests reach 0.7600 and gradient
> boosting 0.7542 against 0.7296. Mean ROC-AUC over the 10 two-class tasks is 0.819, yet mean
> recall at the 0.5 threshold is only 0.579. All learning results are exact simulations; on
> ibm_fez the trained circuits reproduce 130,500 exact expectation values with correlation 0.977,
> at a mean score of 0.763 after readout correction against 0.773 exactly. We do not establish
> that 145 qubits help, that joint training beats independent training, or that per-task scores
> survive leakage-resistant re-splitting.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

