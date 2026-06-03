---
title: Simulators
type: concept
sources:
  - raw/articles/a-functional-taxonomy-of-world-models.md
related:
  - "[[world-models]]"
  - "[[renderers]]"
  - "[[planners]]"
  - "[[sim-to-real-gap]]"
  - "[[marble]]"
created: 2026-06-03
updated: 2026-06-03
confidence: high
---

# Simulators

Simulators are world models whose functional output is state: geometry, physical properties, dynamics, materials, and other structure that humans and programs can inspect or compute on.

## Why They Matter

Simulation is the bridge between visual generation and embodied action. If a model captures the structural backbone of a world, it can support both rendering and planning.

## Consumers

- Human professionals need inspectable, editable, physically plausible worlds for design, architecture, film, engineering, and games.
- Machine agents need interactive training grounds for robotics, autonomous driving, reinforcement learning, and safety-critical scenario testing.

## Hard Problems

Simulator training data is much scarcer than internet video. Generated 3D scenes can look plausible while violating scale, geometry, or physics. Multi-physics simulation remains expensive, and the [[sim-to-real-gap]] limits real-world transfer.

## Robot RL Training Surface

These robot-RL papers make [[simulators]] operational rather than merely representational. [[massively-parallel-simulation]] supplies the interaction data needed for [[reinforcement-learning]], while stabilization methods such as [[critic-optimization]] and [[normalization-in-rl]] determine whether that simulator throughput can become deployable policies.
