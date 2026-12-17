---
aliases: ["Quantum HiPPO State-Space Memory via Schrödingerization, LCHS, and QSVT: Exact Block-Encodings, Interaction-Picture Fast-Forwarding, and Honest Resource Limits"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.26402"
url: "http://arxiv.org/abs/2612.26402v1"
published: "2026-12-16T11:34:56Z"
ingested: "2026-12-17T12:18:46Z"
authors:
  - "Amin Ebrahimi"
---

# Quantum HiPPO State-Space Memory via Schrödingerization, LCHS, and QSVT: Exact Block-Encodings, Interaction-Picture Fast-Forwarding, and Honest Resource Limits

## Abstract

> Structured State Space Models (SSMs) built on High-order Polynomial Projection Operators (HiPPO)
> compress long sequential histories via linear ordinary differential equations (ODEs), yet
> existing quantum SSM proposals wrap variational circuits around classical layers without
> dynamics-level complexity guarantees. We formulate the HiPPO memory ODE directly as a quantum
> linear-dynamics problem combining Schrödingerization, Linear Combination of Hamiltonian
> Simulation (LCHS), and Quantum Singular Value Transformation (QSVT). We prove that the scaled
> Legendre generator satisfies $A = VΘV - \hat{N} = \frac{1}{2}(I + K + vv^\top)$, guaranteeing
> strict dissipativity ($A + A^\top \succeq I$) while revealing strong non-normality: $ρ(A) = N$
> whereas $\|A\|_2 = Θ(N^2)$. Using a Cuccaro ripple-carry adder and linear combination of
> unitaries (LCU), we construct and verify at the gate level an explicit block-encoding $U_A$ on
> $2n + O(1)$ qubits with normalization $α_A = 2N^2 - 1$ ($α_A/\|A\|_2 \to π$), and prove a log-
> time reduction requiring evolution time $\ln L$. For the Fourier variant (HiPPO-FouT), we
> resolve a $0.30$-error closure pitfall via Dirichlet endpoint averaging ($A_F = 2qq^\top + D$),
> prove linear norm $\|A_F\|_2 \approx 3.43\,N$, and fast-forward $e^{-Dτ}$ in $O(n)$ gates.
> Finally, we establish an end-to-end resource ledger incorporating Holevo readout bounds, energy-
> capture post-selection ceilings $p^\star$, classical $\ell_2$-sampling dequantization, memory
> capacity vs.\ variational QRNNs, and genomic fingerprint benchmarks.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

