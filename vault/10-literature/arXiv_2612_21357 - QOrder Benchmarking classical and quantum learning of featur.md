---
aliases: ["QOrder: Benchmarking classical and quantum learning of feature interactions by varying measurement body order"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.21357"
url: "http://arxiv.org/abs/2612.21357v1"
published: "2026-12-14T02:36:31Z"
ingested: "2026-12-16T01:52:05Z"
authors:
  - "Haitao Wang"
  - "Cheng Xue"
  - "Zhicheng Zhao"
  - "Huanyu Liu"
  - "Zhaoyun Chen"
  - "Guoping Guo"
---

# QOrder: Benchmarking classical and quantum learning of feature interactions by varying measurement body order

## Abstract

> In many machine learning tasks, the effect of one input feature depends on the values of others.
> In a quantum learning model, information about features can likewise be carried jointly by
> correlations among entangled qubits. This connection raises the question of how quantum and
> classical models learn interactions involving different numbers of features. We introduce
> QOrder, a synthetic dataset of nine binary classification tasks. At each input dimension, we
> generate tasks from a fixed quantum teacher circuit by varying the number of qubits in each
> measurement term. Fourier analysis shows that increasing this number produces targets whose
> Fourier components involve more features on average. Classical models trained on raw inputs
> generally lose accuracy as the mean interaction order increases. Providing periodic or explicit
> interaction features narrows the gap, yet all three quantum models achieve higher mean test
> accuracy than every classical model evaluated on each task. By making interaction order
> controllable, QOrder offers a way to identify which target structures favor quantum learning and
> to develop classical representations that better capture those structures.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

