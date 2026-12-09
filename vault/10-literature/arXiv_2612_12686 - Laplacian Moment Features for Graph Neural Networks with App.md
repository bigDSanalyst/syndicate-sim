---
aliases: ["Laplacian Moment Features for Graph Neural Networks with Applications to Telecommunications Fraud Detection"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.12686"
url: "http://arxiv.org/abs/2612.12686v1"
published: "2026-12-08T08:01:56Z"
ingested: "2026-12-09T19:55:03Z"
authors:
  - "Satoshi Kanno"
  - "Hiroki Goto"
  - "Yoshi-aki Shimada"
  - "Adam Connolly"
  - "Ahmed Bhayat"
  - "Cahit Kargı"
  - "Colin Krawchuk"
  - "Ifan Williams"
  - "Ismail Akhalwaya"
  - "Kevin Xie"
  - "Kentaro Yamamoto"
  - "Nikhil Khatri"
  - "Pranav Kalidindi"
  - "Stephen Clark"
---

# Laplacian Moment Features for Graph Neural Networks with Applications to Telecommunications Fraud Detection

## Abstract

> Graph neural networks (GNNs) have achieved strong performance on graph-structured data, but
> standard message-passing architectures can struggle to distinguish structures with similar local
> neighborhoods. We introduce finite-power Laplacian moments derived from the Hodge Laplacian as
> multiscale, higher-order structural features for augmenting GNN representations. Unlike Betti
> numbers, which describe global topology, finite-power Laplacian moments retain information from
> low-eigenvalue spectral components and can therefore capture structural characteristics at
> intermediate scales. As the power increases, they converge to normalized Betti numbers, linking
> finite-scale spectral information with global topological invariants. From a diffusion-like
> perspective, the simplicial order determines the structural dimension being observed, while the
> power controls the observation scale. We compute these features on node-centered ego-graphs and
> concatenate them with conventional node features before GNN training. Experiments on stochastic
> block models show that Laplacian moments capture mesoscale community structure. Synthetic
> experiments using motifs that are indistinguishable by the one-dimensional Weisfeiler-Leman test
> demonstrate that the proposed features provide structural information that standard message
> passing cannot readily capture. On a telecommunications fraud-detection benchmark, adding
> Laplacian moments consistently improves GNN performance across multiple evaluation metrics.
> These results demonstrate that finite-power Laplacian moments are practical spectral-topological
> features for graph-based learning and motivate their future use in quantum-assisted feature
> generation for high-order and polynomially increasing scale problems.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

