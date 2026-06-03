---
      title: "Reinforcement Learning"
      type: concept
      sources:
        - raw/papers/arxiv-2505-22642-fasttd3.md
- raw/papers/arxiv-2604-04539-flashsac.md
- raw/papers/arxiv-2512-01996-sim-to-real-humanoid-locomotion-15-minutes.md
- raw/papers/arxiv-2509-25174-xqc.md
- raw/papers/arxiv-2502-15280-hyperspherical-normalization.md
- raw/papers/pdfs/arxiv-2505-22642-fasttd3.pdf
- raw/papers/pdfs/arxiv-2604-04539-flashsac.pdf
- raw/papers/pdfs/arxiv-2512-01996-sim-to-real-humanoid-locomotion-15-minutes.pdf
- raw/papers/pdfs/arxiv-2509-25174-xqc.pdf
- raw/papers/pdfs/arxiv-2502-15280-hyperspherical-normalization.pdf
      related:
        - "[[off-policy-rl]]"
- "[[fast-robot-rl]]"
- "[[humanoid-control]]"
- "[[planners]]"
- "[[simulators]]"
      created: 2026-06-03
      updated: 2026-06-03
      confidence: high
      ---

      # Reinforcement Learning


      Reinforcement learning is a policy-learning framework in which an agent improves behavior through interaction and reward. In this wiki it connects [[simulators]] and [[planners]]: simulation supplies scalable interaction data, while the learned policy outputs actions.

      ## Body-Based Synthesis

      The ingested papers emphasize that deep RL's bottleneck is not just sample count. The practical bottlenecks are critic instability, ill-conditioned optimization, non-stationary replay data, reward design, exploration in high-dimensional action spaces, and the wall-clock cost of sim-to-real iteration.

