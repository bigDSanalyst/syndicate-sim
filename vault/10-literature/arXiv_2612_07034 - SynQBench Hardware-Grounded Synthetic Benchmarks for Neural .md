---
aliases: ["SynQBench: Hardware-Grounded Synthetic Benchmarks for Neural Quantum Error Correction Decoders"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.07034"
url: "http://arxiv.org/abs/2612.07034v1"
published: "2026-12-04T08:03:57Z"
ingested: "2026-12-07T18:21:58Z"
authors:
  - "Adrian Liu"
  - "Yifei Cui"
  - "Boyu Jin"
  - "Wan-Hsuan Lin"
  - "Hanyu Wang"
  - "Jason Cong"
---

# SynQBench: Hardware-Grounded Synthetic Benchmarks for Neural Quantum Error Correction Decoders

## Abstract

> Neural decoders for quantum error correction (QEC) rely heavily on synthetic data for both
> training and evaluation. However, the field currently lacks standardized, hardware-grounded
> benchmarks. Consequently, existing studies commonly depend on custom datasets with simplified
> noise assumptions, compromising the data quality and limiting the hardware relevance of
> resulting conclusions. In this work, we introduce SynQBench, a hardware-grounded synthetic
> benchmark for neural QEC decoders. SynQBench integrates device-dependent physical profiles and
> empirical calibrations into a circuit-aware noise model, enabling the scalable generation of
> faithful, labeled syndrome data. We validate the statistical fidelity of SynQBench against
> Google's Willow processor measurements, achieving an $8.2\times$ reduction in the mean absolute
> error of detector-event rates relative to the widely used SI1000 model, alongside closer
> agreement with hardware spatial and temporal correlations that persists even after enhancing
> baselines with calibration. Furthermore, we demonstrate dual downstream value of SynQBench
> across the decoder development lifecycle: training on SynQBench reduces hardware logical error
> rates by $30.6$ to $52.5\%$ relative to conventional baselines, and by $12.6$ to $18.7\%$
> relative to their calibrated versions, across four decoder architectures, while evaluating on
> SynQBench narrows the sim-to-real gap in logical error rate by more than $16\times$ across 24
> trained decoders and ranks them nearly as the hardware does. Together, these results position
> SynQBench as a standardized, hardware-grounded foundation for reproducible neural QEC decoder
> development and assessment.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

