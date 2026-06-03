---
title: "Actor-Critic Agents"
type: concept
sources:
  - raw/papers/arxiv-2510-13704v1-simplicial-embeddings.md
  - raw/papers/pdfs/arxiv-2510-13704v1-simplicial-embeddings.pdf
related:
  - "[[reinforcement-learning]]"
  - "[[critic-optimization]]"
  - "[[off-policy-rl]]"
  - "[[proximal-policy-optimization]]"
  - "[[simplicial-embeddings]]"
created: 2026-06-03
updated: 2026-06-03
confidence: high
---

# Actor-Critic Agents

Actor-critic agents maintain a policy actor and value-function critic. The actor chooses actions; the critic estimates returns and provides learning signal.

## Failure Mode

Bootstrapped critic targets and evolving policies make actor-critic learning non-stationary. This can amplify errors: critic representation problems affect value estimates, and value errors affect actor updates.

## SEM Thread

The SEM paper proposes representation constraints as a lightweight way to stabilize actor-critic learning across FastTD3, FastSAC, PPO, and related methods.
