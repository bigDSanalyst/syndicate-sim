---
aliases: ["Quantum Spectral Adapter: Parameter-Efficient Fine-Tuning of Large Language Models via Spectral-Block Parameterized Quantum Circuits"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.10917"
url: "http://arxiv.org/abs/2612.10917v1"
published: "2026-12-07T12:08:53Z"
ingested: "2026-12-08T17:37:11Z"
authors:
  - "Zhaoqun Sun"
  - "Ningyi Xie"
  - "Jinshan Zhang"
  - "Jiaqi Liu"
  - "Wending Zhao"
---

# Quantum Spectral Adapter: Parameter-Efficient Fine-Tuning of Large Language Models via Spectral-Block Parameterized Quantum Circuits

## Abstract

> Spectral parameter-efficient fine-tuning exploits the spectral structure of pretrained weights
> to guide task-specific updates, enabling more effective use of a limited trainable parameter
> budget. However, broader spectral coverage increases the parameter cost of joint dense
> transformations. We introduce a multi-block spectral adaptation framework that partitions the
> leading singular directions into contiguous blocks. Its classical implementation, the Multi-
> Block Spectral Adapter (MBSA), employs Cayley-parameterized orthogonal transformations to adapt
> these blocks independently. Building on MBSA, we propose the Quantum Spectral Adapter (QSA),
> which uses paired parameterized quantum circuits to construct compact real-valued spectral
> blocks through two-sided transformations of frozen singular-value matrices. A shared
> initialization-compensation mechanism preserves the pretrained mapping at initialization.
> Experiments using classical simulation show that both methods outperform three classical and
> four quantum-assisted PEFT baselines on CPsyCoun dialogue-generation text-overlap metrics and on
> CH-R1-Math strict answer matching. MBSA achieves the lowest perplexity on all three datasets.
> QSA uses the fewest trainable parameters among all evaluated methods, with a 92.19\% reduction
> relative to MBSA at matched spectral coverage, while maintaining perplexity close to the second-
> best method.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

