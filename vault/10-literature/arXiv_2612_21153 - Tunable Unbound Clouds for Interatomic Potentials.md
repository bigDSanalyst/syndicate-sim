---
aliases: ["Tunable Unbound Clouds for Interatomic Potentials"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.21153"
url: "http://arxiv.org/abs/2612.21153v1"
published: "2026-12-13T21:03:15Z"
ingested: "2026-12-16T01:52:05Z"
authors:
  - "Can Polat"
  - "Mustafa Kurban"
  - "Erchin Serpedin"
  - "Hasan Kurban"
---

# Tunable Unbound Clouds for Interatomic Potentials

## Abstract

> Molecular interactions arise from extended electron distributions, yet point-atom potentials
> typically model local bonding and long-range interactions separately. We introduce TUCIP
> (Tunable Unbound Clouds for Interatomic Potentials), a conservative $O(3)$-equivariant potential
> that learns both from energies and forces alone. Each atom anchors one anisotropic Gaussian
> cloud and carries $k$ mobile valence clouds whose shared geometry determines local overlap,
> electrostatic screening, and dispersion. With one mobile cloud per atom, TUCIP achieves state-
> of-the-art energy and force accuracy across molecular and protein benchmarks. A linear probe of
> the frozen model shows that retaining the learned cloud positions reduces dipole error on unseen
> molecules by 15.5% relative to placing the same charges on the nuclei. With only the anchored
> clouds, TUCIP evaluates energies and forces for a 2,002-atom solvated protein using less than 5
> GiB of memory on a single consumer GPU.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

