---
aliases: ["Certified Training Removes Low-Weight Failures of Neural Quantum Error Correction Decoders"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.11630"
url: "http://arxiv.org/abs/2612.11630v1"
published: "2026-12-07T18:27:20Z"
ingested: "2026-12-08T17:37:11Z"
authors:
  - "Kazi Mahathir Rahman"
  - "Kazi Yeasir Arafat"
---

# Certified Training Removes Low-Weight Failures of Neural Quantum Error Correction Decoders

## Abstract

> A surface code of distance d promises to correct every set of up to t = floor((d-1)/2) faults,
> which is why its logical error rate falls like p^(t+1). Neural decoders are judged by average
> error rates, which cannot show whether they keep this promise. We check it exactly: counting a
> fault as one mechanism of the circuit's detector error model, we enumerate every set of one and
> two faults. Under circuit-level noise, the graph neural network (GNN) decoders of Lange et al.
> fail on 27 of 1.4 million fault pairs at d=5 and on 8 of 18.1 million at d=7, and NVIDIA's pre-
> decoders fail on hundreds of pairs at d=5. In direct stratified simulation, this makes the d=7
> GNN worse than matching below p ~ 2.4x10^-4, about four times below the noise of today's
> hardware, so the requirement is forward-looking. Attacks miss such failures: on the d=5 GNN, the
> best of seven searches finds 81% of the failing pairs. Certified training is adversarial
> training whose inner maximisation is exact enumeration and whose stopping rule is the
> certificate. It removed every pair failure of the GNN in 5 of 5 seeds at d=5 (the full
> guarantee) and 3 of 3 at d=7 (pairs only; triples are not certified), and of NVIDIA's pre-
> decoders in 3 of 4 runs (at up to 5.5% more held-out failures). Plain fine-tuning left 30 or
> more failing pairs in every completed seed. At d=7 the deployable fix is a lookup guard that
> provably handles every set of up to three faults: with it, the released GNN has 0.50 times
> matching's logical error rate at p = 2x10^-4 (95% interval 0.45 to 0.55), and pair-certified
> training lowers this slightly (0.46 to 0.47), significantly for some seeds only. Certified
> training is the fix when the network must stand alone.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

