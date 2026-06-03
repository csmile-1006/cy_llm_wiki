---
title: "Simplicial Embeddings"
type: concept
sources:
  - raw/papers/arxiv-2510-13704v1-simplicial-embeddings.md
  - raw/papers/pdfs/arxiv-2510-13704v1-simplicial-embeddings.pdf
related:
  - "[[representation-geometry-in-rl]]"
  - "[[representation-collapse]]"
  - "[[sample-efficiency]]"
  - "[[actor-critic-agents]]"
  - "[[fast-robot-rl]]"
created: 2026-06-03
updated: 2026-06-03
confidence: high
---

# Simplicial Embeddings

Simplicial embeddings, or SEM, are representation layers that partition a latent vector into groups and apply a group-wise softmax. The result lies on a product of simplices, giving bounded, sparse, differentiable features.

## In Actor-Critic RL

SEM is used as an architectural prior rather than an auxiliary loss. In [[simplicial-embeddings-improve-sample-efficiency-in-actor-critic-agents]], SEM is inserted into actor and/or critic networks. Actor-side SEM, especially near the penultimate actor layer, gives the strongest reported gains.

## Mechanism

SEM is meant to preserve feature diversity under non-stationary training. The paper links this to higher effective rank, fewer dormant neurons, lower TD error, lower critic disagreement, and more stable policy gradients.
