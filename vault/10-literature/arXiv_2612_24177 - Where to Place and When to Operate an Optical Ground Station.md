---
aliases: ["Where to Place and When to Operate an Optical Ground Station: a Machine Learning Based Approach"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.24177"
url: "http://arxiv.org/abs/2612.24177v1"
published: "2026-12-15T10:30:02Z"
ingested: "2026-12-16T16:39:39Z"
authors:
  - "Gianluca De Santis"
  - "Hannah Thiel"
  - "Lukas Tiefenthaler"
  - "Matthias Gritzner"
  - "Kimia Mohammadi"
  - "Paul J. Godin"
  - "Agustin Sanchez"
  - "Konstantin Kravtsov"
  - "Sana Amairi-Pyka"
  - "Thomas Jennewein"
  - "Eleni Diamanti"
  - "James A. Grieve"
  - "Jasminder S. Sidhu"
---

# Where to Place and When to Operate an Optical Ground Station: a Machine Learning Based Approach

## Abstract

> Atmospheric turbulence is a major obstacle to high-performance and reliable free-space optical
> links for satellite communications. Its spatial and temporal variability presents two distinct
> challenges for optical ground station (OGS) deployment and operational scheduling: identifying
> favourable sites for new stations and selecting which station is prioritised when multiple OGSs
> share simultaneous satellite visibility. We develop two machine-learning approaches, exploiting
> ground-level observations, that address both challenges by estimating and forecasting the
> atmospheric Fried parameter, $r_0$. For site assessment, a XGBoost classifier estimates the
> distribution of turbulence regimes at different candidate locations, achieving cross-site
> overlap scores of $79-92\%$ between predicted and observed turbulence distributions. For
> operational scheduling, our intra-night forecasting framework predicts turbulence evolution from
> an initial two hours of observation, combining a Long Short-Term Memory network for quantitative
> forecasting with a Random Forest classifier to predict whether turbulence conditions will
> improve, remain stable, or deteriorate. We use a simplified analytical model of adaptive-optics-
> assisted decoy-state downlink BB84 to establish a relationship between $r_0$ and pass-averaged
> secure key rate, connecting atmospheric conditions to quantum communication performance.
> Together, these results demonstrate the potential of meteorology-driven machine learning to
> inform OGS deployment and scheduling, providing a timely data-driven decision for future quantum
> networking applications.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

