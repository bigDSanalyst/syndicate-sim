---
aliases: ["Deploying Tensor Network classifiers on IBM quantum computers"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.38735"
url: "http://arxiv.org/abs/2612.38735v1"
published: "2026-12-23T09:52:22Z"
ingested: "2026-12-24T13:11:30Z"
authors:
  - "Maximilian R. Scharf"
  - "Carlo Divari"
  - "Gino Bishop"
  - "Timo Felser"
  - "Marco Trenti"
---

# Deploying Tensor Network classifiers on IBM quantum computers

## Abstract

> We deploy a predictor for the full 10-class MNIST handwritten digits dataset and the Fashion-
> MNIST dataset on the latest Nighthawk R2 ibm_phoenix chip, setting a new record on reported test
> accuracies from quantum inference. To that end, we develop Quantum Tree Tensor Networks (QTTN)
> for standard Quantum Machine Learning (QML) applications, leveraging their unique architecture
> to enable dynamical reuse of qubits. This allows for trading circuit width against depth and
> consequently addressing quantum problems that were previously beyond the reach of NISQ hardware
> capabilities. As circuits are trained classically, keeping the QTTN's bond dimension low
> confines the depth of the transpiled circuits to practical bounds, albeit at the cost of the
> models' expressivity. Mapped to quantum hardware, we achieve test accuracies of 88.2% and 75.9%,
> for the MNIST and Fashion-MNIST dataset, respectively. To the best of our knowledge, these are
> the highest numbers reported to date achieved via quantum inference, indicating that QTTNs are a
> viable path for scaling QML beyond toy problems on current NISQ devices.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

