---
aliases: ["High-Performance Neural Decoding with Fault-Configuration Estimates and Crosstalk-Aware Training"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.50397"
url: "http://arxiv.org/abs/2612.50397v1"
published: "2026-12-31T12:44:25Z"
ingested: "2027-01-01T14:27:39Z"
authors:
  - "Gao-Xiang Tang"
  - "Wen-Ding Zhao"
---

# High-Performance Neural Decoding with Fault-Configuration Estimates and Crosstalk-Aware Training

## Abstract

> Fault-tolerant quantum computing requires fast and accurate decoders, and machine learning (ML)
> offers a competitive approach. Many high-performance ML decoders are trained to predict only
> final logical flips, which do not provide the intermediate corrections needed for non-Clifford
> feedforward. We propose an ML decoder based on message passing that returns an estimated fault
> configuration and achieves lower logical error rates in memory experiments and more accurate
> feedforward information in lattice surgery than Tesseract and RelayBP. Furthermore, our model
> can be trained for specific noise models. Under a noise model with many crosstalk channels,
> training the decoder at the expected crosstalk strength lowers the logical error rate without
> enlarging the decoding graph.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

