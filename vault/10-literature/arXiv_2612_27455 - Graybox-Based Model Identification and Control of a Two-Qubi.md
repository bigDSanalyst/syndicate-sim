---
aliases: ["Graybox-Based Model Identification and Control of a Two-Qubit System"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.27455"
url: "http://arxiv.org/abs/2612.27455v1"
published: "2026-12-16T19:34:17Z"
ingested: "2026-12-18T11:56:38Z"
authors:
  - "Abhiram Nallamalli"
  - "Shantanu Misra"
  - "Mayra Amezcua"
  - "Gregory Quiroz"
---

# Graybox-Based Model Identification and Control of a Two-Qubit System

## Abstract

> Correlated noise is a significant source of error in contemporary quantum devices and remains a
> fundamental challenge for both characterization and control. In this work, we develop a graybox
> machine-learning approach for modeling and suppressing noisy dynamics in a two-qubit system. The
> method combines a physics-based whitebox description of controlled evolution with a neural-
> network blackbox that learns control-dependent noise operators directly from measurement data.
> Using datasets generated from dynamical decoupling sequences, the model is trained to predict
> expectation values for a tomographically complete set of two-qubit observables and initial
> states. We demonstrate that it accurately reconstructs key temporal and static noise features,
> including noise power spectra for spatiotemporally correlated noise, unwanted quantum crosstalk
> strengths, and coherent over-rotation errors due to gate imperfections. The resulting model is
> then employed as a surrogate for model-based quantum control, where it is coupled to a genetic
> algorithm to discover noise-tailored dynamical decoupling sequences. Filter-function analysis
> confirms that the optimized sequences reduce overlap with both temporal and static noise
> contributions. Together, these results demonstrate that graybox modeling provides an
> interpretable framework for two-qubit noise characterization and control, and suggest a path
> toward larger multi-qubit settings.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

