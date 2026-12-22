---
aliases: ["Quantum Machine-Learning Heads on DeepVariant Representations: Accuracy, Attribution and the Path to Quantum Hardware"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.34688"
url: "http://arxiv.org/abs/2612.34688v1"
published: "2026-12-21T12:47:06Z"
ingested: "2026-12-22T13:26:10Z"
authors:
  - "Javier Lazaro"
  - "Nicolás Fernández-Otero"
  - "Jorge Vázquez-Pérez"
  - "José Daniel Viqueira"
---

# Quantum Machine-Learning Heads on DeepVariant Representations: Accuracy, Attribution and the Path to Quantum Hardware

## Abstract

> Before quantum machine learning (QML) can be useful in genomics, it has to work inside the
> pipelines that produce genomic results. Yet it is often evaluated on isolated benchmarks. We
> measure what a quantum component adds when it is attached to DeepVariant, a mature deep-learning
> variant caller, and what changes when it is moved from simulation to a quantum computer.
> Internal DeepVariant representations from Illumina and Oxford Nanopore Technologies (ONT) data
> are classified by hybrid variational quantum classifiers (VQCs) and by quantum-kernel models,
> and compared with classical heads trained on the same inputs. On a held-out individual, a
> 5-qubit VQC falls within the range of a classical head across five training seeds, whereas a
> 3-qubit VQC makes clearly more errors. Multimodal quantum kernels reduce errors relative to
> DeepVariant by a similar amount as a classical kernel and a classical fusion head trained on the
> same data; the gain therefore arises from the representation and from multimodal fusion, not
> from the quantum component. Finally, we follow the VQC heads through finite-shot training, a
> calibrated noise model and execution on the QMIO quantum computer. In emulation, finite shots
> cause no appreciable loss, and neither does simulated noise when the model is trained with it.
> On the quantum computer the outcome differs. Under three increasingly strict versions of the
> protocol, the same 3-qubit model misclassifies between 518 and 868 of 999 candidates, whereas
> with the noise model built from the calibration in force it misclassifies 2 or 3, and a model
> trained without noise makes fewer errors on the device than the model trained with the noise
> model. These results provide a realistic assessment of where QML currently stands in a genomic
> workflow. They do not show a quantum advantage, but they provide a reusable protocol for
> evaluating future quantum models in genomic pipelines.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

