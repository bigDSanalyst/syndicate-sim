---
aliases: ["Self-Consistent Quantum Bayes Neurons"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.35082"
url: "http://arxiv.org/abs/2612.35082v1"
published: "2026-12-21T15:59:41Z"
ingested: "2026-12-24T13:11:30Z"
authors:
  - "Gabriel Escrig"
  - "M. A. Martin-Delgado"
---

# Self-Consistent Quantum Bayes Neurons

## Abstract

> We introduce a quantum neuron whose activation is not a postulated scalar nonlinearity but a
> self-consistent Bayesian retrodiction. Starting from the noncommutative minimum-change rule of
> quantum Bayesian inference, we show that it factorizes into a fixed Petz recovery map and an
> Uhlmann unitary that aligns a reference state with the model prediction; when the reference is
> the input itself, this unitary becomes a state-controlled gate,
> $N(σ)=\mathrm{Petz}(U_σσU_σ^\dagger)$, which is the entire source of nonlinearity. The neuron is
> linear on commuting evidence and admits a single-copy heralded implementation on pure evidence,
> whereas no protocol with a bounded number of copies is exact on an explicit mixed-qubit family.
> Bosonic Gaussian states make the neuron exactly solvable: it closes in covariance space, where
> $U_σ$ is represented by a real symplectic matrix $S_σ$ computable in closed form from the input
> covariance. With an identity model channel, it becomes a covariance-controlled squeezer.
> Homodyne estimation and feedforward implement this activation at finite precision without
> success postselection or non-Gaussian gates. We prove that fixed Gaussian networks with an
> affine readout of second moments give decision functions affine in the input covariance, whereas
> the neuron generates non-affine ones. A two-neuron layer surpasses a learned affine baseline on
> squeezing-detection and XOR tasks, with all control and readout copies counted. The activation
> is thus derived rather than engineered, and its quantum output can feed further quantum layers.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

