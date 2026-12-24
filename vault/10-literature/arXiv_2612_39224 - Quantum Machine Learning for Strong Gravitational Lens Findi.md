---
aliases: ["Quantum Machine Learning for Strong Gravitational Lens Finding: A Study of Image Encodings"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.39224"
url: "http://arxiv.org/abs/2612.39224v1"
published: "2026-12-23T14:41:44Z"
ingested: "2026-12-24T13:11:30Z"
authors:
  - "Farida Farsian"
  - "Francesco Schillirò"
  - "Andrea Bulgarelli"
  - "Carlo Burigana"
  - "Vincenzo Cardone"
  - "Massimo Meneghetti"
  - "Giuseppe Murante"
  - "Nicolò Parmiggiani"
  - "Alessandro Rizzo"
  - "Giuseppe Sarracino"
  - "Roberto Scaramella"
  - "Vincenzo Testa"
  - "Tiziana Trombetti"
  - "Fabio Roberto Vitello"
---

# Quantum Machine Learning for Strong Gravitational Lens Finding: A Study of Image Encodings

## Abstract

> Quantum machine learning (QML) is frequently proposed for image classification, yet on realistic
> scientific imagery quantum models rarely match convolutional neural networks (CNNs). This work
> is, to our knowledge, the first to apply QML to image classification in the field of strong
> gravitational lens finding which is the binary classification of survey cutouts as lens or non-
> lens dataset. Because the way a classical image is mapped into a quantum state (the encoding) is
> the decisive design choice on near-term hardware, we carry out a systematic study of image
> encodings for this task. Holding a variational quantum classifier (VQC) fixed, we vary only the
> encoding across five strategies: amplitude encoding, matrix product state (MPS) encoding, raw-
> pixel principal-component encoding with data re-uploading, a wavelet encoding with supervised
> coefficient selection, and a quanvolutional layer with integrated encoding, and compare against
> classical CNN baselines and a quantum transfer-learning model. We find that performance is
> governed not by how faithfully an encoding reproduces the image, but by whether it exposes
> class-discriminative structure: high-fidelity reconstructions of the raw pixels classify no
> better than coarse ones. We introduce a cheap, cross-validated separability probe that ranks
> encodings without any circuit training and correctly predicts end-to-end behavior; guided by it,
> a VQC operating on learned features reaches 92.7% test accuracy, matching a strong Inception CNN
> 92.1% with only 240 trainable quantum parameters. We intend these results, and the public
> pipeline behind them, as a starting point for quantum lens finding in forthcoming surveys.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

