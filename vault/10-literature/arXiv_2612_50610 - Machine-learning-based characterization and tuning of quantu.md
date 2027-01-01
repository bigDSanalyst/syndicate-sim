---
aliases: ["Machine-learning-based characterization and tuning of quantum dot arrays from simulated charge-sensor data"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.50610"
url: "http://arxiv.org/abs/2612.50610v1"
published: "2026-12-31T14:43:25Z"
ingested: "2027-01-01T14:27:39Z"
authors:
  - "Jacob R. Taylor"
  - "Katharina Laubscher"
  - "Sankar Das Sarma"
---

# Machine-learning-based characterization and tuning of quantum dot arrays from simulated charge-sensor data

## Abstract

> We develop a machine-learning framework for the automated characterization and tuning of quantum
> dot arrays from realistically simulated charge-sensor data generated with the electrostatic
> modeling package QDFlow. First, a sensor-to-occupation network reconstructs absolute charge
> occupations from the noisy sensor signals, achieving a classification accuracy of $\approx98\%$
> on the test set. The network can identify charge sectors even when no recognizable zero-
> occupation reference is present and retains reconstruction fidelities above $95\%$ on local
> four-dot windows in arrays containing up to 20 dots. Second, using the reconstructed occupations
> as inputs to separate networks, we infer effective onsite energies and charging interactions
> with only a modest reduction in accuracy compared with exact occupation inputs. Finally, a
> target-conditioned tuning network predicts plunger-voltage adjustments that bring the normalized
> onsite energies toward specified targets. Using reconstructed occupations, iterative tuning
> reduces the RMSE of the normalized onsite energies from $2.221$ initially to $0.283$ after one
> plunger-voltage update and $0.280$ after three updates. Together, these results provide a proof-
> of-principle demonstration of a machine-learning pipeline for quantum-dot array characterization
> and tuning based on simulated charge-sensor measurements.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

