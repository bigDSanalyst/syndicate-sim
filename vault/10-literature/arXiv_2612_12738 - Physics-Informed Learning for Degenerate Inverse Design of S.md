---
aliases: ["Physics-Informed Learning for Degenerate Inverse Design of Surface Acoustic Wave Resonators"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.12738"
url: "http://arxiv.org/abs/2612.12738v1"
published: "2026-12-08T08:37:08Z"
ingested: "2026-12-09T19:55:03Z"
authors:
  - "Zeji Li"
  - "Yu-Yuan Chen"
  - "Tie-Fu Li"
  - "Yu-xi Liu"
---

# Physics-Informed Learning for Degenerate Inverse Design of Surface Acoustic Wave Resonators

## Abstract

> Inverse design of surface acoustic wave resonators seeks layouts that reproduce a target
> admittance while satisfying geometric constraints. Geometrically distinct layouts can meet the
> same specification, so fitting a single generating layout can penalize valid alternatives. We
> use the physical origin of this inverse-design degeneracy to guide a multihead neural network. A
> half-wavelength shift of the gap between the interdigital transducer (IDT) and a reflector
> nearly restores the round-trip phase, and the reflection saturates once a reflector spans
> several amplitude decay lengths. Periodic gap supervision retains phase information without
> selecting a branch. Reflector labels constrain only short gratings, and the network predicts
> complete layouts in selected half-wavelength gap intervals. A coupling-of-modes (COM) model
> calibrated by finite-element calculations supplies the training responses and verifies, after
> fabrication projection, the twenty candidate layouts returned in one network evaluation. On 2000
> independent COM targets, mean target success is 96.7%, compared with 69.0% for a mixture-density
> network and 36.7% for gradient-boosted phase regression with half-wavelength enumeration. The
> multihead network finds valid designs on at least two gap branches for 93.8% of the targets. The
> success advantage is largest for short IDTs, and absolute gap labels lose about a quarter of the
> solved targets. The predicted alternatives include shorter saturated reflectors and allow a
> given resonator to be redesigned for fewer electrodes or smaller active area at the same
> spectral tolerance.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

