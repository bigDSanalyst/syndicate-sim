---
aliases: ["Learning What to Measure: Cost-Aware RL-Guided Readout Selection for Hybrid Quantum Neural Networks"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.09774"
url: "http://arxiv.org/abs/2612.09774v1"
published: "2026-12-06T14:43:29Z"
ingested: "2026-12-08T17:37:11Z"
authors:
  - "Saim Rehman"
  - "Nouhaila Innan"
  - "Muhammad Shafique"
---

# Learning What to Measure: Cost-Aware RL-Guided Readout Selection for Hybrid Quantum Neural Networks

## Abstract

> Hybrid quantum neural networks (HQNNs) commonly use fixed Pauli-$Z$ readouts, although the
> measured observables determine which quantum-state properties are supplied to the classical
> prediction head. We formulate readout selection as a cost-aware sequential design problem. A
> reinforcement learning approach based on a deep Q-network constructs a readout through masked
> addition, removal, and termination actions over single-qubit Pauli observables and ring-neighbor
> correlations. Candidate models are trained using exact expectation values and ranked by finite-
> shot validation accuracy penalized by observable count, qubit-wise-commuting measurement
> settings, and shot executions. Across fixed readouts, test accuracy varies by 49.53 percentage
> points on Fashion-MNIST and 28.54 points on Ants&Bees, with the eight qubit, depth-three HQNN
> architecture, training protocol, and shot budget held fixed. Compared with random search, the
> DQN-selected readouts reduce measurement settings and shot executions by 33.3% and normalized
> measurement cost by approximately 31.0%, while retaining 97.0% and 96.0% of random-search
> accuracy on Fashion-MNIST and Ants&Bees, respectively. Evaluation across shot budgets, circuit
> configurations, and simulated noise further shows that preferred readouts depend on the dataset
> and operating condition. These results establish measurement readout as an explicit accuracy--
> cost design variable for HQNNs.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

