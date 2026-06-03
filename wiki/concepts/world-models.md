---
title: World Models
type: concept
sources:
  - raw/articles/a-functional-taxonomy-of-world-models.md
related:
  - "[[pomdp]]"
  - "[[renderers]]"
  - "[[simulators]]"
  - "[[planners]]"
  - "[[spatial-intelligence]]"
created: 2026-06-03
updated: 2026-06-03
confidence: high
---

# World Models

A world model is a learned or constructed representation of how a world behaves across space, time, state, observation, and action. In the current AI discourse, the term is overloaded: image/video generators, physics simulators, robot planning systems, and game-like interactive models can all be called world models.

## Functional View

The useful question is not only "does this system model the world?" but "what does it output?"

- [[renderers]] output observations.
- [[simulators]] output state.
- [[planners]] output actions.

These are projections of the same underlying capacity: structured knowledge of geometry, physics, dynamics, and action consequences.

## Agent Loop

The grounding loop comes from [[pomdp]] framing: an agent takes an action, the world state changes, the agent receives an observation, and the cycle repeats. Different world-model systems expose different parts of this loop.

## Research Direction

The frontier is moving toward unified systems that can render scenes, simulate physical structure, and plan actions from a shared representation. The central tension is that visual realism, physical validity, and action usefulness impose different training data and optimization pressures.
