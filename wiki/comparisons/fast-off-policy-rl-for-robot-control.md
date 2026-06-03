---
title: "Fast Off-Policy RL For Robot Control"
type: comparison
sources:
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
  - "[[reinforcement-learning]]"
  - "[[off-policy-rl]]"
  - "[[fast-robot-rl]]"
  - "[[critic-optimization]]"
  - "[[humanoid-control]]"
  - "[[sim-to-real-gap]]"
  - "[[representation-geometry-in-rl]]"
created: 2026-06-03
updated: 2026-06-03
confidence: high
---

# Fast Off-Policy RL For Robot Control

| Source | Base Thread | Main Body-Level Contribution | Robot/Control Emphasis |
|---|---|---|---|
| [[fasttd3-simple-fast-and-capable-reinforcement-learning-for-humanoid-control|FastTD3]] | TD3 | Distills parallel simulation, large batches, distributional critics, CDQ, and tuned hyperparameters into a fast baseline; also shows reward design may need algorithm-specific tuning. | HumanoidBench, IsaacLab, MuJoCo Playground, Booster T1 sim-to-real |
| [[flashsac-fast-and-stable-off-policy-reinforcement-learning-for-high-dimensional-robot-control|FlashSAC]] | SAC | Scales data/model while reducing updates, then stabilizes bootstrapped critics with BN/RMSNorm, cross-batch value prediction, distributional reward scaling, WN, and noise repetition. | High-dimensional manipulation, humanoid locomotion, Unitree G1 sim-to-real |
| [[learning-sim-to-real-humanoid-locomotion-in-15-minutes]] | FastSAC/FastTD3 | Provides a practical full-body humanoid recipe: joint-limit-aware action bounds, normalization, average-Q choice, compact rewards, domain randomization, and deployment-oriented tuning. | Unitree G1 and Booster T1 velocity tracking and whole-body tracking |
| [[xqc-well-conditioned-optimization-accelerates-deep-reinforcement-learning|XQC]] | SAC | Uses Hessian conditioning to motivate BN+WN+distributional CE loss; argues critic optimization landscape is the sample-efficiency bottleneck. | 70 proprioceptive and vision continuous-control tasks |
| [[hyperspherical-normalization-for-scalable-deep-reinforcement-learning|SimbaV2]] | SAC | Uses hyperspherical feature/weight constraints, LERP, categorical value learning, reward scaling/bounding, and LR decay to enable model and UTD scaling. | 57 continuous-control tasks with strong HBench/DMC scaling evidence |
| [[simplicial-embeddings-improve-sample-efficiency-in-actor-critic-agents|Simplicial Embeddings]] | Actor-critic representation geometry | Adds a product-of-simplices feature bottleneck that improves sample efficiency, effective rank, TD error, and critic disagreement without extra auxiliary losses. | FastTD3/FastSAC/PPO, HumanoidBench, Booster T1, IsaacGym, Atari, MTBench |

## Synthesis

The body-level pattern is stronger than the abstracts suggest: fast robot RL is becoming a critic-stability, systems-throughput, and representation-geometry problem. [[simulators]] provide data; [[off-policy-rl]] reuses it; [[critic-optimization]] and [[normalization-in-rl]] decide whether scale helps or destabilizes; [[representation-geometry-in-rl]] influences whether actors and critics stay sample-efficient under non-stationarity.
