---
aliases: ["Quantum Best Arm Identification with Limited Round of Adaptivity: Lower Bounds and Algorithms"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.05168"
url: "http://arxiv.org/abs/2612.05168v1"
published: "2026-12-03T07:44:01Z"
ingested: "2026-12-04T14:17:08Z"
authors:
  - "Haoran Li"
  - "Chen Wang"
  - "Xuchuang Wang"
---

# Quantum Best Arm Identification with Limited Round of Adaptivity: Lower Bounds and Algorithms

## Abstract

> Best arm identification, also known as pure exploration, is a fundamental problem in the multi-
> armed bandit (MAB) model. The problem has received attention from the quantum computing
> perspective, and recent quantum algorithms have achieved $O(n/Δ_{[2]})$ query complexity for
> identifying the best arm with high constant probability. Here, and throughout, we use $Δ_{[2]}$
> to denote the mean reward gap between the best and second-best arms. Despite the quadratic
> speed-up in query complexity, all of these algorithms require $Ω(\log(1/Δ_{[2]}))$ or $Ω(\log
> n)$ adaptive rounds that switch between quantum and classical computation. Motivated by the
> practical cost of adaptivity on quantum hardware, where each round incurs substantial resource
> overhead, we study quantum best arm identification with no or very limited adaptivity. On the
> lower bound side, we prove that any non-adaptive quantum algorithm must make $Ω(n\log n)$
> queries when $Δ_{[2]}=O(1)$, establishing a separation between adaptive and non-adaptive
> algorithms. To complement this lower bound, we present an algorithm that identifies the best arm
> with high constant probability using $O(n/Δ_{[2]})$ queries and only $\ceil{\logstar(n)}+1$
> adaptive rounds. En route to the lower bound, we show that the instances and techniques used to
> prove adaptivity lower bounds for classical bandits, such as those of Agarwal et al. [COLT'17],
> do not extend to the quantum setting. As such, we adopt the polynomial method to prove our
> adaptivity lower bounds. To the best of our knowledge, this represents the first application of
> the polynomial method in this context, which may be of independent interest.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

