---
title: Partially Observable Markov Decision Process
type: concept
sources:
  - raw/articles/a-functional-taxonomy-of-world-models.md
related:
  - "[[world-models]]"
  - "[[planners]]"
  - "[[simulators]]"
created: 2026-06-03
updated: 2026-06-03
confidence: high
---

# Partially Observable Markov Decision Process

A POMDP frames interaction as a loop among agent, action, hidden world state, and observation. The state is the underlying reality of the world at a moment; observations are partial views of that state; actions are interventions that change the state.

## Relevance To World Models

Fei-Fei Li's taxonomy uses the POMDP loop to disambiguate [[world-models]]:

- [[renderers]] produce observations.
- [[simulators]] produce state.
- [[planners]] produce actions.

This makes the taxonomy functional rather than architectural.
