---
aliases: ["Gate-Level Implementation of the Quantum Pathwise Lasso"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.05447"
url: "http://arxiv.org/abs/2612.05447v1"
published: "2026-12-03T10:44:50Z"
ingested: "2026-12-04T14:17:08Z"
authors:
  - "Nausherwan Malik"
  - "Muhammad Faryad"
  - "Tushar Vaidya"
---

# Gate-Level Implementation of the Quantum Pathwise Lasso

## Abstract

> Quantum algorithms for the pathwise Lasso offer a quadratic improvement in query complexity over
> classical search, while their implementation costs remain unquantified. We construct gate-level
> circuit implementations of Doriguello et al.'s exact and approximate quantum selectors, validate
> them through circuit simulations and component tests, and report their gate counts and qubit
> requirements. A division-free comparator compares joining times exactly on encoded data. For
> finite precision, we derive sufficient conditions to preserve individual joining decisions and
> prove that their dependence on the decision margin cannot be removed in the worst case.
> Efficient arithmetic techniques reduce the number of Toffoli gates by a factor of up to 74, at
> the expense of additional qubits. With explicit tree lookup, each oracle call requires $Θ(D)$
> gates for $D$ candidate features, giving a total search cost of $Θ(D^{3/2})$ gates, compared
> with $Θ(D)$ for a classical scan at fixed row count and precision. In the worst case, any
> selector using stateless, measurement-free row lookups requires $\tildeΩ(D^{3/2})$ gates, which
> identifies data access as the main obstacle to a gate-level speedup. We also implement the
> dequantised classical baseline of Doriguello et al. and characterise its sampling requirements
> on the tested designs.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

