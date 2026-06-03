---
      title: "Twin Delayed Deep Deterministic Policy Gradient"
      type: concept
      sources:
        - raw/papers/arxiv-2505-22642-fasttd3.md
- raw/papers/arxiv-2512-01996-sim-to-real-humanoid-locomotion-15-minutes.md
- raw/papers/pdfs/arxiv-2505-22642-fasttd3.pdf
- raw/papers/pdfs/arxiv-2512-01996-sim-to-real-humanoid-locomotion-15-minutes.pdf
      related:
        - "[[off-policy-rl]]"
- "[[fast-robot-rl]]"
- "[[distributional-critics]]"
      created: 2026-06-03
      updated: 2026-06-03
      confidence: high
      ---

      # Twin Delayed Deep Deterministic Policy Gradient


      Twin Delayed Deep Deterministic Policy Gradient, usually abbreviated TD3, is an off-policy actor-critic algorithm for continuous control.

      ## FastTD3 Thread

      FastTD3 shows TD3 can be made into a fast humanoid-control baseline through implementation and training-regime choices rather than a new architecture. The 15-minute humanoid paper then uses FastTD3 as one half of a practical full-body sim-to-real recipe.

