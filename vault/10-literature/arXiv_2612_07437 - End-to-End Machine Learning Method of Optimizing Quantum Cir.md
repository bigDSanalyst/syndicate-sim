---
aliases: ["End-to-End Machine Learning Method of Optimizing Quantum Circuit using ZX-Calculus"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.07437"
url: "http://arxiv.org/abs/2612.07437v1"
published: "2026-12-04T13:13:29Z"
ingested: "2026-12-07T18:21:58Z"
authors:
  - "Xue Chen"
  - "Tao Zhang"
  - "Yadong Wu"
  - "Xiaodi Li"
  - "Linghui Chen"
---

# End-to-End Machine Learning Method of Optimizing Quantum Circuit using ZX-Calculus

## Abstract

> Quantum circuit optimization is essential for practical implementation of quantum algorithms on
> physical platforms and ZX-calculus offers a flexible language for circuit simplification through
> rewriting the diagram sequentially. However, circuit extraction from an arbitrary diagram
> remains a major obstacle to applying ZX-calculus to circuit optimization. To address this
> bottleneck, we trained an agent called extractor to extract quantum circuits from ZX-diagrams.
> By integrating it into the training process of another agent (optimizer), we realize an end-to-
> end machine learning workflow in the sense that the whole rewriting process is controlled by
> models without heuristic strategies designed by human. Moreover, we introduce a tunable
> normalized objective that further enables policies with different priorities among T, two-qubit,
> and total-gate reduction. Numerical experiments show that the learned optimizer outperforms
> classical algorithms in PyZX library in mean two-qubit and total-gate reduction on Clifford
> circuits, while on Clifford+T circuits it maintains competitive T reduction while substantially
> improving two-qubit and total-gate reduction behavior.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

