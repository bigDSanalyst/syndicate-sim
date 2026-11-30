---
aliases: ["A Hybrid Deep Learning and Variational Quantum Circuit Approach for TREC Question Classification"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2611.37051"
url: "http://arxiv.org/abs/2611.37051v1"
published: "2026-11-27T08:12:00Z"
ingested: "2026-11-30T18:16:48Z"
authors:
  - "SK Saif Ibna Ezhar Arko"
  - "Zijia Zhao"
  - "Maha A. Metawei"
---

# A Hybrid Deep Learning and Variational Quantum Circuit Approach for TREC Question Classification

## Abstract

> We investigate the feasibility and computational cost of a hybrid quantum-classical pipeline
> combining a convolutional neural network (CNN) with a variational quantum circuit (VQC) for
> binary classification of description (DESC) and human (HUM) questions in the TREC dataset.
> Trainable word embeddings and convolutional layers extract features, which are projected onto
> four rotation angles and processed by a simulated four-qubit circuit. A classical control
> replaces the circuit with a linear layer. The models were evaluated on a balanced subset of 174
> training and 44 test questions obtained by pooling and re-splitting the official TREC files.
> Test questions were restricted to vocabulary present in the training set, limiting comparability
> with the official test split. After 20 epochs with a single random seed, the hybrid model using
> Aer GPU simulation achieved 97.73% accuracy (43/44), compared with 95.45% (42/44) for the
> classical control. The small test set, single-seed evaluation and different training conditions
> preclude attribution of an accuracy advantage to the quantum layer. Training required 10,127
> seconds for the Aer GPU configuration and 1.3 seconds for the classical control. These timings
> are configuration-dependent and do not establish an intrinsic computational cost of the hybrid
> architecture. Repeated parameter-shift evaluations likely contributed to the overhead, although
> further profiling is needed. The results demonstrate the feasibility of the approach under
> simulation while highlighting its computational limitations.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

