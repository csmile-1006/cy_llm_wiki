---
title: Sim-To-Real Gap
type: concept
sources:
  - raw/articles/a-functional-taxonomy-of-world-models.md
related:
  - "[[simulators]]"
  - "[[planners]]"
  - "[[world-models]]"
created: 2026-06-03
updated: 2026-06-03
confidence: high
---

# Sim-To-Real Gap

The sim-to-real gap is the difference between behavior learned or validated in simulation and behavior that occurs in the real world.

## In This Source

The gap is presented as one of the central barriers for [[simulators]] and embodied [[planners]]. Even if simulation is the linchpin for world models, real deployment depends on how well simulated dynamics transfer to reality.

## Fast Off-Policy Robot RL Thread

The new arXiv robot-RL sources add a concrete training-speed angle to the sim-to-real gap. [[learning-sim-to-real-humanoid-locomotion-in-15-minutes]] shows that strong [[domain-randomization]], compact rewards, and stabilized FastSAC/FastTD3 can make full-body humanoid iteration minutes-scale. [[flashsac-fast-and-stable-off-policy-reinforcement-learning-for-high-dimensional-robot-control]] shows a more architecture-heavy path where norm-constrained off-policy RL shortens Unitree G1 sim-to-real training under a comparable pipeline.
