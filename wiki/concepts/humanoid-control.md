---
      title: "Humanoid Control"
      type: concept
      sources:
        - raw/papers/arxiv-2505-22642-fasttd3.md
- raw/papers/arxiv-2604-04539-flashsac.md
- raw/papers/arxiv-2512-01996-sim-to-real-humanoid-locomotion-15-minutes.md
- raw/papers/pdfs/arxiv-2505-22642-fasttd3.pdf
- raw/papers/pdfs/arxiv-2604-04539-flashsac.pdf
- raw/papers/pdfs/arxiv-2512-01996-sim-to-real-humanoid-locomotion-15-minutes.pdf
      related:
        - "[[reinforcement-learning]]"
- "[[fast-robot-rl]]"
- "[[sim-to-real-gap]]"
- "[[domain-randomization]]"
- "[[whole-body-tracking]]"
      created: 2026-06-03
      updated: 2026-06-03
      confidence: high
      ---

      # Humanoid Control


      Humanoid control is high-dimensional whole-body continuous control. It is a hard test for RL because policies must balance, move, recover from perturbations, and transfer from simulated dynamics to hardware.

      ## Body-Based Synthesis

      The humanoid papers stress that raw simulator throughput is not enough. Full-body control needs action-bound choices, normalization, robust reward design, randomization, and checks for deployable gait quality. [[learning-sim-to-real-humanoid-locomotion-in-15-minutes]] makes this explicit by tuning both algorithm details and reward structure for real G1/T1 deployment.

