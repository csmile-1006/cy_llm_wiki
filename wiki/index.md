---
title: "World Models Index"
type: index
created: 2026-06-03
updated: 2026-06-03
---

# World Models Index

## Overview

- [[overview]] - High-level synthesis of this wiki.

## Sources

- [[sources/a-functional-taxonomy-of-world-models|A Functional Taxonomy of World Models]] - Fei-Fei Li and World Labs taxonomy separating world models by functional output: observations, state, and actions.
- [[sources/fasttd3-simple-fast-and-capable-reinforcement-learning-for-humanoid-control|FastTD3]] - Body-read notes on TD3 recipe, design choices, experiments, reward-design caveat, and sim-to-real use.
- [[sources/flashsac-fast-and-stable-off-policy-reinforcement-learning-for-high-dimensional-robot-control|FlashSAC]] - Body-read notes on SAC scaling, critic stabilization, exploration, broad experiments, and sim-to-real Unitree G1 results.
- [[sources/learning-sim-to-real-humanoid-locomotion-in-15-minutes|Learning Sim-to-Real Humanoid Locomotion in 15 Minutes]] - Body-read notes on recipe details, minimalist rewards, domain randomization, locomotion, whole-body tracking, and deployment.
- [[sources/xqc-well-conditioned-optimization-accelerates-deep-reinforcement-learning|XQC]] - Body-read notes on critic Hessian conditioning, BN+WN+CE architecture, experiments, efficiency, and ablations.
- [[sources/hyperspherical-normalization-for-scalable-deep-reinforcement-learning|Hyperspherical Normalization for Scalable Deep RL]] - Body-read notes on SimbaV2 hyperspherical architecture, scaling analysis, online RL results, and design study.
- [[sources/simplicial-embeddings-improve-sample-efficiency-in-actor-critic-agents|Simplicial Embeddings Improve Sample Efficiency in Actor-Critic Agents]] - Body-read notes on SEM, representation collapse, actor/critic insertion points, FastTD3/FastSAC/PPO experiments, and limitations.

## Concepts

- [[world-models]] - Persistent concept page for world models as representations of space, time, state, observation, and action.
- [[pomdp]] - Agent-action-state-observation loop used to ground the taxonomy.
- [[renderers]] - World models that output observations.
- [[simulators]] - World models that output state and computable structure.
- [[planners]] - World models that output actions, including learned robot policies.
- [[spatial-intelligence]] - Capability target for machines that understand and interact with physical or virtual worlds.
- [[sim-to-real-gap]] - Transfer gap between simulation and real-world behavior.
- [[reinforcement-learning]] - Policy learning through interaction and reward.
- [[actor-critic-agents]] - Policy/value-function agents vulnerable to bootstrapped non-stationarity.
- [[off-policy-rl]] - RL from replayed state-action distributions rather than only current-policy data.
- [[sample-efficiency]] - Environment interactions needed to reach target performance.
- [[fast-robot-rl]] - Fast robot-policy training through off-policy RL, simulator throughput, stable critics, and representation geometry.
- [[humanoid-control]] - High-dimensional whole-body robot control.
- [[massively-parallel-simulation]] - Running many simulated environments to accelerate policy learning.
- [[domain-randomization]] - Variation of simulated conditions to improve real-world transfer.
- [[reward-design-for-robot-rl]] - Deployment-sensitive objective design for robot policies.
- [[soft-actor-critic]] - SAC base algorithm used by FlashSAC, XQC, and SimbaV2.
- [[twin-delayed-ddpg]] - TD3 base algorithm used by FastTD3-style recipes.
- [[proximal-policy-optimization]] - PPO on-policy actor-critic baseline.
- [[critic-optimization]] - Stabilizing value-function learning under bootstrapping.
- [[normalization-in-rl]] - Norm and scale control for stable RL optimization.
- [[distributional-critics]] - Distributional value estimation used for critic stability.
- [[effective-learning-rate]] - Plasticity/stability diagnostic used by XQC and SimbaV2.
- [[hessian-conditioning]] - Critic loss-landscape analysis central to XQC.
- [[hyperspherical-normalization]] - SimbaV2's unit-sphere constraint family.
- [[representation-geometry-in-rl]] - Latent-space constraints such as hyperspheres and simplices.
- [[representation-collapse]] - Feature-rank/dormancy failure mode under non-stationary learning.
- [[simplicial-embeddings]] - Product-of-simplices representation layer for sample-efficient actor-critic learning.
- [[replay-buffer-scaling]] - FlashSAC's large-buffer data-coverage thread.
- [[noise-repetition]] - FlashSAC's lightweight temporally correlated exploration method.
- [[whole-body-tracking]] - Humanoid motion-following task family.

## Entities

- [[world-labs]] - Organization associated with Fei-Fei Li's world-model and spatial-intelligence work.
- [[marble]] - World Labs system positioned between rendering and simulation.

## Comparisons

- [[renderers-vs-simulators-vs-planners]] - Table comparing outputs, goals, risks, and examples for the three functions.
- [[fast-off-policy-rl-for-robot-control]] - Body-based comparison of FastTD3, FlashSAC, 15-minute humanoid locomotion, XQC, SimbaV2, and SEM.

## Questions
