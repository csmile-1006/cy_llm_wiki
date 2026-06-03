---
      title: "Massively Parallel Simulation"
      type: concept
      sources:
        - raw/papers/arxiv-2505-22642-fasttd3.md
- raw/papers/arxiv-2604-04539-flashsac.md
- raw/papers/arxiv-2512-01996-sim-to-real-humanoid-locomotion-15-minutes.md
- raw/papers/pdfs/arxiv-2505-22642-fasttd3.pdf
- raw/papers/pdfs/arxiv-2604-04539-flashsac.pdf
- raw/papers/pdfs/arxiv-2512-01996-sim-to-real-humanoid-locomotion-15-minutes.pdf
      related:
        - "[[simulators]]"
- "[[reinforcement-learning]]"
- "[[fast-robot-rl]]"
- "[[sim-to-real-gap]]"
      created: 2026-06-03
      updated: 2026-06-03
      confidence: high
      ---

      # Massively Parallel Simulation


      Massively parallel simulation runs many simulated environments concurrently to increase data throughput for RL. It turns [[simulators]] into high-throughput training surfaces for [[planners]].

      ## What The Papers Add

      FastTD3 treats parallel environments as a source of data diversity for deterministic policy gradients. FlashSAC pushes the regime further with 1024 parallel environments and a large replay buffer. The 15-minute humanoid paper shows that this throughput matters most when sim-to-real iteration requires repeated retraining after hardware reveals modeling gaps.

