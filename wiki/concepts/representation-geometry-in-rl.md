---
title: "Representation Geometry In RL"
type: concept
sources:
  - raw/papers/arxiv-2510-13704v1-simplicial-embeddings.md
  - raw/papers/pdfs/arxiv-2510-13704v1-simplicial-embeddings.pdf
related:
  - "[[simplicial-embeddings]]"
  - "[[hyperspherical-normalization]]"
  - "[[normalization-in-rl]]"
  - "[[critic-optimization]]"
  - "[[sample-efficiency]]"
created: 2026-06-03
updated: 2026-06-03
confidence: high
---

# Representation Geometry In RL

Representation geometry in RL refers to architectural or regularization choices that shape the latent space used by policies and value functions.

## Current Examples

- [[hyperspherical-normalization]] constrains features/weights to unit-sphere geometry.
- [[simplicial-embeddings]] constrain features to products of simplices.
- [[normalization-in-rl]] controls scale through BN, RMSNorm, L2 normalization, reward scaling, or related mechanisms.

## Why It Matters

The SEM paper argues that a better geometric prior can improve [[sample-efficiency]] without sacrificing the wall-clock advantages of [[fast-robot-rl]].
