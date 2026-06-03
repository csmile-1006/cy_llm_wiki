---
title: "Representation Collapse"
type: concept
sources:
  - raw/papers/arxiv-2510-13704v1-simplicial-embeddings.md
  - raw/papers/pdfs/arxiv-2510-13704v1-simplicial-embeddings.pdf
related:
  - "[[representation-geometry-in-rl]]"
  - "[[critic-optimization]]"
  - "[[actor-critic-agents]]"
  - "[[simplicial-embeddings]]"
created: 2026-06-03
updated: 2026-06-03
confidence: high
---

# Representation Collapse

Representation collapse is the loss of useful diversity in learned features. In deep RL it can appear as dormant neurons, low feature rank, unstable value estimates, and poor policy gradients.

## RL-Specific Cause

Actor-critic training is non-stationary: replay distributions and bootstrap targets drift as the policy changes. The SEM paper argues this makes critics and actors especially vulnerable to feature collapse.

## Local Link

This complements [[critic-optimization]] and [[normalization-in-rl]]: those pages focus on value-function scale and conditioning, while [[simplicial-embeddings]] focus on the geometry and sparsity of the representation feeding the actor/critic.
