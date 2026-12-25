---
aliases: ["Gap-Agnostic Ground-State Preparation via Quantum Bandits"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.40272"
url: "http://arxiv.org/abs/2612.40272v1"
published: "2026-12-24T04:01:55Z"
ingested: "2026-12-25T13:00:03Z"
authors:
  - "Mohsen Heidari"
  - "Mehrdad Moharrami"
  - "Alireza Tavakoli"
  - "Qin Zhang"
---

# Gap-Agnostic Ground-State Preparation via Quantum Bandits

## Abstract

> Preparing the ground state of a Hamiltonian is a central task in quantum computation. Existing
> near-optimal algorithms assume both a known lower bound on the spectral gap and access to an
> initial state with guaranteed ground-state overlap. We give ground-state preparation algorithms
> that require neither. For an $n$-dimensional Hamiltonian $H$ with $\|H\|\leα$, accessed through
> Hamiltonian evolution, our algorithm prepares a unique ground state using
> $\tilde{O}(α\sqrt{d_{\rm eff}}/Δ)$ queries, where $Δ$ is the unknown spectral gap and $d_{\rm
> eff}\le n-1$ is an effective excitation dimension that weights each excited level by its inverse
> squared distance from the ground energy. For a class of Hamiltonians, we prove lower bound
> $Ω(α\sqrt{d_{\rm eff}}/Δ)$ matching this dependence up to polylogarithmic factors. This upper
> bound is never worse than the cold-start baseline $\tilde{O}(α\sqrt{n}/Δ)$ and can be
> quadratically better. Without any uniqueness promise, we prepare a state whose energy is at most
> $\varepsilon$ above the ground energy using $\tilde{O}(α\sqrt{n}/\varepsilon)$ queries, which is
> optimal up to polylogarithmic factors. When a guiding state with $γ>0$ overlap with the ground
> state is available, our methods exploit it while still requiring no gap bound, achieving an
> instance-dependent upper bound $\tilde{O}((α/γ)\sqrt{\mathcal{L}_H})$, where $\mathcal{L}_H$
> depends on all excitation levels of $H$. The leading term in this bound never exceeds that of
> prior gap-free algorithms. Our starting point is a reduction from ground-state preparation to
> best-arm identification in a new model of hidden-basis quantum multi-armed bandits, in which the
> arms are unknown orthonormal states rather than named basis states. The same approach also gives
> improved bounds for preparing the stationary state of reversible Markov chains.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

