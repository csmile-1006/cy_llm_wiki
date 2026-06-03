---
    title: "FastTD3: Simple, Fast, and Capable Reinforcement Learning for Humanoid Control"
    type: source-summary
    sources:
      - raw/papers/arxiv-2505-22642-fasttd3.md
  - raw/papers/pdfs/arxiv-2505-22642-fasttd3.pdf
    related:
      - "[[reinforcement-learning]]"
  - "[[off-policy-rl]]"
  - "[[twin-delayed-ddpg]]"
  - "[[distributional-critics]]"
  - "[[humanoid-control]]"
  - "[[fast-robot-rl]]"
  - "[[massively-parallel-simulation]]"
  - "[[reward-design-for-robot-rl]]"
  - "[[sim-to-real-gap]]"
      - "[[fast-off-policy-rl-for-robot-control]]"
    created: 2026-06-03
    updated: 2026-06-03
    confidence: high
    ---

    # FastTD3: Simple, Fast, and Capable Reinforcement Learning for Humanoid Control

    Source notes: `raw/papers/arxiv-2505-22642-fasttd3.md`  
    Local PDF: `raw/papers/pdfs/arxiv-2505-22642-fasttd3.pdf`  
    arXiv: [2505.22642](https://arxiv.org/abs/2505.22642)  
    DOI: [https://doi.org/10.48550/arXiv.2505.22642](https://doi.org/10.48550/arXiv.2505.22642)  
    Authors: Younggyo Seo, Carmelo Sferrazza, Haoran Geng, Michal Nauman, Zhao-Heng Yin, Pieter Abbeel  
    Submitted: 2025-05-28

    ## Thesis

    A deliberately simple TD3-based recipe can be a strong fast baseline for humanoid control when paired with massively parallel simulation, large batches, distributional critics, and tuned hyperparameters.

    ## Body-Based Notes

    - Method: builds on TD3 with parallel environments, a very large batch regime, a C51-style distributional critic, clipped double Q-learning in the no-layer-norm setting, and implementation choices aimed at wall-clock speed.
- Design ablations: parallel environments accelerate learning by improving data diversity; large batches stabilize critic learning; distributional critics help in most cases but introduce support hyperparameters; reward functions tuned for PPO can yield undesirable FastTD3 gaits.
- Experiments: evaluates on HumanoidBench, IsaacLab, and MuJoCo Playground, with FastTD3 runs aggregated over three seeds on a single A100 setup.
- Result pattern: solves many HumanoidBench tasks within a few hours, trains locomotion faster than PPO in IsaacLab/MuJoCo Playground, and uses Booster T1 sim-to-real experiments to show practical transfer.
- Limitations/future: authors emphasize this is a distilled baseline rather than a novelty claim; FastSAC variant is faster than vanilla SAC but unstable, and newer scalable-RL ideas such as SimbaV2-style stabilization are suggested as future additions.

    ## Local Connections

    [[reinforcement-learning]], [[off-policy-rl]], [[twin-delayed-ddpg]], [[distributional-critics]], [[humanoid-control]], [[fast-robot-rl]], [[massively-parallel-simulation]], [[reward-design-for-robot-rl]], [[sim-to-real-gap]], [[fast-off-policy-rl-for-robot-control]].
