---
      title: "Reward Design For Robot RL"
      type: concept
      sources:
        - raw/papers/arxiv-2505-22642-fasttd3.md
- raw/papers/arxiv-2512-01996-sim-to-real-humanoid-locomotion-15-minutes.md
- raw/papers/pdfs/arxiv-2505-22642-fasttd3.pdf
- raw/papers/pdfs/arxiv-2512-01996-sim-to-real-humanoid-locomotion-15-minutes.pdf
      related:
        - "[[humanoid-control]]"
- "[[fast-robot-rl]]"
- "[[sim-to-real-gap]]"
      created: 2026-06-03
      updated: 2026-06-03
      confidence: high
      ---

      # Reward Design For Robot RL


      Reward design for robot RL is the choice of objective terms that shape the learned policy. The body readings show reward design is algorithm-dependent and deployment-dependent.

      ## Local Notes

      FastTD3 observes that a PPO-tuned reward can produce poor FastTD3 gaits, while FastTD3-specific penalties produce smoother behavior. The 15-minute humanoid paper intentionally uses compact reward sets with fewer terms, plus curricula, to keep sim-to-real iteration fast and less brittle.

