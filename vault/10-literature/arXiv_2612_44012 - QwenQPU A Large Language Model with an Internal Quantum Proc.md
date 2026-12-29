---
aliases: ["QwenQPU: A Large Language Model with an Internal Quantum Processing Unit"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.44012"
url: "http://arxiv.org/abs/2612.44012v1"
published: "2026-12-27T23:10:49Z"
ingested: "2026-12-29T14:29:37Z"
authors:
  - "Xi Zhao"
  - "Jianhong Lv"
  - "Xuejun Zhang"
  - "Qisen Wu"
  - "Xiangxu Mu"
  - "Jingbo Wang"
  - "Ximo Wang"
  - "Yunlong Yu"
  - "Ji-Qian Qin"
---

# QwenQPU: A Large Language Model with an Internal Quantum Processing Unit

## Abstract

> We used weight-space programming to build QwenQPU, a language model with a classical quantum
> circuit simulator encoded in the weights of four standard Qwen layers. Without gradient
> training, these layers store complex amplitudes in recurrent memory, apply gates and compute
> event probabilities over successive forward calls. On 48 supplied circuits, the same checkpoint
> solved 4 tasks with access to the simulator disabled and all 48 with access enabled, at an
> absolute tolerance of $5\times10^{-5}$ for both requested probabilities. Qiskit also solved all
> 48 matched requests with lower latency. The compiler specifies where each amplitude resides,
> allowing us to verify the stored states to a normalized infidelity below $7.1\times10^{-12}$. In
> a separate one-qubit experiment, reversing the sign of one stored amplitude shifted the output
> probability from 14.64% to 85.36%, as predicted.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

