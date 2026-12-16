---
aliases: ["QFedSGD: A Quantum Federated SGD with Bounded Latency"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.19836"
url: "http://arxiv.org/abs/2612.19836v1"
published: "2026-12-12T10:27:17Z"
ingested: "2026-12-16T01:52:05Z"
authors:
  - "Saurav Awasthi"
  - "Debajyoti Bera"
  - "Bapi Chatterjee"
---

# QFedSGD: A Quantum Federated SGD with Bounded Latency

## Abstract

> Federated optimisation enables training machine learning models over distributed and
> heterogeneous clients while preserving data locality and privacy. Recent works in quantum
> computing have demonstrated provable speedup for stochastic gradient-based optimisation in an
> oracle-based setting using quantum variance reduction techniques. In this work, we study whether
> such quantum advantages extend to the federated settings. We present QFedSGD, a quantum
> federated stochastic gradient descent algorithm for a distributed network of a quantum server
> and quantum clients. Our algorithm retains the quantum speedup over classical federated SGD,
> does not use quantum communication channels, and guarantees a worst-case latency bound. QFedSGD
> is powered by a QME++, a quantum algorithm to reduce the mean and variance of a multi-
> dimensional output of a quantum process. We also present a pluggable secure aggregation module
> that preserves client privacy but at the cost of pre-shared entangled qubits. Our results
> suggest that quantum resources may offer attractive advantages in distributed optimisation.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

