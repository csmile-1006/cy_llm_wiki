---
title: "World Models Overview"
type: overview
sources:
  - raw/articles/a-functional-taxonomy-of-world-models.md
  - raw/papers/arxiv-2505-22642-fasttd3.md
  - raw/papers/pdfs/arxiv-2505-22642-fasttd3.pdf
  - raw/papers/arxiv-2604-04539-flashsac.md
  - raw/papers/pdfs/arxiv-2604-04539-flashsac.pdf
  - raw/papers/arxiv-2512-01996-sim-to-real-humanoid-locomotion-15-minutes.md
  - raw/papers/pdfs/arxiv-2512-01996-sim-to-real-humanoid-locomotion-15-minutes.pdf
  - raw/papers/arxiv-2509-25174-xqc.md
  - raw/papers/pdfs/arxiv-2509-25174-xqc.pdf
  - raw/papers/arxiv-2502-15280-hyperspherical-normalization.md
  - raw/papers/pdfs/arxiv-2502-15280-hyperspherical-normalization.pdf
  - raw/papers/arxiv-2510-13704v1-simplicial-embeddings.md
  - raw/papers/pdfs/arxiv-2510-13704v1-simplicial-embeddings.pdf
related:
  - "[[index]]"
  - "[[world-models]]"
  - "[[renderers-vs-simulators-vs-planners]]"
  - "[[fast-off-policy-rl-for-robot-control]]"
  - "[[fast-robot-rl]]"
  - "[[representation-geometry-in-rl]]"
created: 2026-06-03
updated: 2026-06-03
confidence: medium
---

# World Models Overview

This wiki currently has two connected threads:

1. A functional taxonomy of [[world-models]] from Fei-Fei Li and the [[world-labs]] team.
2. A body-read fast robot-RL thread showing how [[simulators]] can train action-producing [[planners]] through scalable [[reinforcement-learning]].

## Current Synthesis

The world-model taxonomy asks what a system outputs in the agent-world loop: [[renderers]] output observations, [[simulators]] output state, and [[planners]] output actions.

The arXiv robot-RL papers make the simulator-planner connection concrete. [[massively-parallel-simulation]] supplies interaction data; [[off-policy-rl]] reuses it; [[critic-optimization]], [[normalization-in-rl]], and [[distributional-critics]] decide whether critic learning stays stable; and [[representation-geometry-in-rl]] now appears as a separate lever for [[sample-efficiency]] through [[simplicial-embeddings]] and [[hyperspherical-normalization]].

## Active Open Threads

- How much physical structure must a renderer learn before it becomes useful as a simulator?
- Which simulator properties matter most for fast robot-policy learning?
- How should the [[sim-to-real-gap]] be measured when policies are trained in minutes?
- Are [[normalization-in-rl]], [[hessian-conditioning]], [[effective-learning-rate]], and [[representation-geometry-in-rl]] the main bottlenecks for scaling actor-critic RL?
- Can fast policy learning become a standard inner loop for evaluating [[world-models]]?
