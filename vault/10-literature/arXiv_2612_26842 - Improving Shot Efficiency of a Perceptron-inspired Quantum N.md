---
aliases: ["Improving Shot Efficiency of a Perceptron-inspired Quantum Neural Network"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.26842"
url: "http://arxiv.org/abs/2612.26842v1"
published: "2026-12-16T15:51:37Z"
ingested: "2026-12-17T12:18:46Z"
authors:
  - "Emiliano Tolotti"
  - "Sebastian Nagies"
  - "Enrico Blanzieri"
---

# Improving Shot Efficiency of a Perceptron-inspired Quantum Neural Network

## Abstract

> The output of a quantum neural network (QNN) is typically an expectation value estimated from a
> finite number of measurement repetitions, or shots, making the required shot count a central
> practical cost. How this cost depends on the architecture has received far less attention than
> expressivity or trainability. We study it for perceptron-like QNNs that use the SWAP test to
> measure the similarity between an encoded input and trainable weights on a single auxiliary
> qubit. We show that their poor low-shot performance stems not from limited expressivity but from
> a built-in signal-to-noise problem: the measured probability never drops below one half, so
> weakly overlapping inputs, the typical case, land where shot noise is largest. We remove this
> bottleneck by entangling the input and weight states before readout, which unlocks the full
> output range, and by adding a structured circuit layer that exposes phase and population
> information the standard SWAP test discards. On spiral and Iris classification benchmarks, the
> modified architecture reaches the original's accuracy with up to two orders of magnitude fewer
> shots, and its best configurations match or exceed standard variational quantum circuits, at the
> cost of additional circuit depth. More broadly, our results show that shot efficiency can be
> built into QNN architectures and should be weighed alongside expressivity in their design.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

