---
title: "Simplicial Embeddings Improve Sample Efficiency in Actor-Critic Agents"
type: source-summary
sources:
  - raw/papers/arxiv-2510-13704v1-simplicial-embeddings.md
  - raw/papers/pdfs/arxiv-2510-13704v1-simplicial-embeddings.pdf
related:
  - "[[simplicial-embeddings]]"
  - "[[representation-collapse]]"
  - "[[representation-geometry-in-rl]]"
  - "[[sample-efficiency]]"
  - "[[actor-critic-agents]]"
  - "[[fast-robot-rl]]"
  - "[[fast-off-policy-rl-for-robot-control]]"
  - "[[fasttd3-simple-fast-and-capable-reinforcement-learning-for-humanoid-control]]"
  - "[[flashsac-fast-and-stable-off-policy-reinforcement-learning-for-high-dimensional-robot-control]]"
  - "[[proximal-policy-optimization]]"
created: 2026-06-03
updated: 2026-06-03
confidence: high
---

# Simplicial Embeddings Improve Sample Efficiency in Actor-Critic Agents

Source notes: `raw/papers/arxiv-2510-13704v1-simplicial-embeddings.md`  
Local PDF: `raw/papers/pdfs/arxiv-2510-13704v1-simplicial-embeddings.pdf`  
arXiv: [2510.13704v1](https://arxiv.org/abs/2510.13704v1)  
DOI: [https://doi.org/10.48550/arXiv.2510.13704](https://doi.org/10.48550/arXiv.2510.13704)  
Authors: Johan Obando-Ceron, Walter Mayor, Samuel Lavoie, Scott Fujimoto, Aaron Courville, Pablo Samuel Castro  
Submitted: 2025-10-15

## Thesis

The paper argues that fast actor-critic algorithms should not only optimize wall-clock speed. They also need better [[sample-efficiency]], especially in robotics and expensive simulators. The proposed fix is [[simplicial-embeddings]]: lightweight representation layers that constrain actor/critic features to products of simplices, creating sparse and bounded representations that reduce [[representation-collapse]] under non-stationary RL training.

## Body-Based Notes

- The introduction frames a speed/sample-efficiency tradeoff: [[fast-robot-rl]] methods such as FastTD3 can solve tasks quickly in wall-clock time but may consume many environment interactions.
- SEM partitions a latent vector into groups and applies group-wise softmax, producing differentiable simplex-valued features without straight-through estimators, auxiliary losses, or reconstruction objectives.
- A CIFAR-10 non-stationarity toy experiment is used to motivate the mechanism: drifting targets increase dormant neurons and reduce effective rank; SEM mitigates this collapse.
- In FastTD3, SEM can be applied to actor, critic, or both. The paper reports the strongest gains from applying SEM to the actor, especially the penultimate actor layer, with `V=64` giving stable gains in the main HumanoidBench ablations.
- Representation diagnostics show SEM increases effective rank, bounds actor feature norms, reduces TD error, lowers critic disagreement, and improves critic-distribution calibration.
- SEM's internal activations become sparser and lower-entropy during training, suggesting that selective feature use is part of the stabilizing effect.
- Compared with C-ReLU, Gumbel + straight-through, and vector quantization, SEM gives stronger return improvements in the reported HumanoidBench comparison.
- The paper tests robustness across FastTD3 design choices: fewer environments, different replay-buffer sizes, batch sizes, CDQ/no-CDQ, distributional/no-distributional critic, and exploration noise scale.
- Broader experiments show SEM improves FastTD3, FastTD3-SimBaV2, FastSAC, PPO on Atari/IsaacGym, Booster T1, MTBench, and FQL offline-to-online adaptation.

## Limitations

SEM can still fail under extreme distribution shift or very sparse rewards. It introduces `L`, `V`, and temperature hyperparameters, and the paper leaves large-scale vision or language-conditioned RL for future work.

## Local Significance

This paper adds a new axis to the existing [[fast-off-policy-rl-for-robot-control]] comparison: representation geometry. Earlier sources in this wiki focus on simulator throughput, critic conditioning, normalization, and distributional critics; SEM suggests a low-overhead way to make those fast methods more sample-efficient.
