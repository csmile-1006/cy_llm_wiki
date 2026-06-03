---
title: "Proximal Policy Optimization"
type: concept
sources:
  - raw/papers/arxiv-2510-13704v1-simplicial-embeddings.md
  - raw/papers/pdfs/arxiv-2510-13704v1-simplicial-embeddings.pdf
related:
  - "[[actor-critic-agents]]"
  - "[[reinforcement-learning]]"
  - "[[sample-efficiency]]"
  - "[[simplicial-embeddings]]"
created: 2026-06-03
updated: 2026-06-03
confidence: high
---

# Proximal Policy Optimization

Proximal Policy Optimization, or PPO, is a widely used on-policy actor-critic method.

## In This Wiki

PPO appears as the default baseline in several robot RL papers because it scales cleanly with parallel simulation, but it often needs more wall-clock or environment interaction than stabilized off-policy alternatives. The SEM paper shows SEM can also improve PPO on Atari and IsaacGym, so the representation-geometry idea is not limited to off-policy TD3/SAC-style agents.
