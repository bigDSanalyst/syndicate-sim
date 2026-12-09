---
aliases: ["Calibrated uncertainty for AI agents on a re-implemented qubit system-identification benchmark: a conformal study"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.12317"
url: "http://arxiv.org/abs/2612.12317v1"
published: "2026-12-08T01:58:02Z"
ingested: "2026-12-09T19:55:03Z"
authors:
  - "Vishwaksena V. Dingari"
  - "Nagendar Gouru"
  - "Sai Praveen Chettupalli"
  - "Narahara Chari Dingari"
---

# Calibrated uncertainty for AI agents on a re-implemented qubit system-identification benchmark: a conformal study

## Abstract

> Agents that fit models to simulated quantum experiments give error bars that miss far more often
> than claimed, and the standard conformal fix restores the average while hiding large gaps
> between groups. We show this on QLB-mini, a single-qubit system-identification task in the style
> of Quantum Lab Bench. It is our own re-implementation, not the original benchmark. An agent sees
> noisy counts and predicts outcome probabilities, each with a 90% interval, at 12 held-out
> settings. Its own intervals cover 0.569 of the true values in-distribution and 0.163 on a harder
> card family. Split conformal calibration brings the average to 0.894, but coverage is 1.000 on
> one card family and 0.756 on another, and only 0.529 and 0.732 under two of our four shifts.
> Learned local scales and conformalized quantile regression give narrower intervals, then lose
> coverage under shift. Among the methods we tested, only labelled data from the shifted
> condition, used for matched recalibration or adaptive conformal inference, brings coverage back
> near 0.90, and it costs width. Language-model agents fare worse: with a prompt that does not
> name the hidden effects, their own intervals cover 0.28 to 0.71, and after calibration the
> intervals are almost as wide as a constant predictor's. Benchmarks for agents should report
> coverage by subgroup and under shift.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

