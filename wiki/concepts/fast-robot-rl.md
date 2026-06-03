---
      title: "Fast Robot RL"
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
        - "[[reinforcement-learning]]"
- "[[off-policy-rl]]"
- "[[humanoid-control]]"
- "[[massively-parallel-simulation]]"
- "[[sim-to-real-gap]]"
- "[[critic-optimization]]"
      created: 2026-06-03
      updated: 2026-06-03
      confidence: high
      ---

      # Fast Robot RL


      Fast robot RL compresses the robot-policy training loop from days/hours toward minutes by combining high-throughput simulation, off-policy data reuse, large batches, stable critics, normalized networks, and deployable reward design.

      ## Current Recipe

      The papers converge on a recipe: use [[massively-parallel-simulation]] to collect diverse data, stabilize the value function with [[critic-optimization]], control scale through [[normalization-in-rl]], and evaluate success not just by return curves but by deployable [[humanoid-control]] behavior.

## Representation Geometry Thread

[[simplicial-embeddings-improve-sample-efficiency-in-actor-critic-agents]] adds a sample-efficiency angle to fast robot RL. Fast actor-critic methods can be wall-clock fast but still interaction-hungry; [[simplicial-embeddings]] improve sample efficiency by constraining feature geometry rather than by changing simulator throughput or critic update rules.
