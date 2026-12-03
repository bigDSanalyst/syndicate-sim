---
aliases: ["On Benchmarking Quantum Algorithms Without Quantum Computers"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.01736"
url: "http://arxiv.org/abs/2612.01736v1"
published: "2026-12-01T13:02:21Z"
ingested: "2026-12-03T06:08:54Z"
authors:
  - "Vedran Dunjko"
---

# On Benchmarking Quantum Algorithms Without Quantum Computers

## Abstract

> Can one benchmark a quantum algorithm at scale without a large quantum computer? Intuitively
> there is a tension: to test an algorithm in every respect one must know what it outputs, so
> benchmarking without limits on a classical computer would amount to simulating the computation.
> Yet for several algorithms proposed as candidates for quantum advantage, and hence believed not
> to be classically simulable, interesting quantities are classically accessible, that is,
> computable without a quantum computer, and from them task-relevant benchmarks follow. Examples
> are the mean solution quality in decoded quantum interferometry, score moments in shallow QAOA,
> and parity moments of classically trained, quantum-deployed generative models. In this note we
> investigate this tension. We ask how informative classically accessible quantities can be before
> computing them becomes as hard as replacing the quantum algorithm classically, using heuristics
> for optimization and generative modeling as examples. We first survey which performance-
> informative quantities, for example various application scores and diversity measures in
> generative modeling, and success probabilities in optimization, can be computed from the
> classically accessible quantities. We then elaborate how a true tension arises only for much
> stronger information than these benchmarks need: approximate expectation values, even of very
> broad classes of tests, do not by themselves yield a classical sampler, whereas conditional
> information, known Fourier support or the circuit description sometimes do. For optimization,
> where a replacement need only find comparably good solutions, partial conditional information
> already suffices. This note draws chiefly on established results and a few direct consequences;
> it does not settle the usefulness or hardness of particular trained models.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

