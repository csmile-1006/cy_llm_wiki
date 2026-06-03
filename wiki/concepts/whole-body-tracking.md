---
      title: "Whole-Body Tracking"
      type: concept
      sources:
        - raw/papers/arxiv-2512-01996-sim-to-real-humanoid-locomotion-15-minutes.md
- raw/papers/pdfs/arxiv-2512-01996-sim-to-real-humanoid-locomotion-15-minutes.pdf
      related:
        - "[[humanoid-control]]"
- "[[domain-randomization]]"
- "[[fast-robot-rl]]"
      created: 2026-06-03
      updated: 2026-06-03
      confidence: high
      ---

      # Whole-Body Tracking


      Whole-body tracking trains a humanoid to follow target human motions across many joints rather than only track velocity commands.

      ## Local Evidence

      The 15-minute humanoid paper trains Unitree G1 whole-body tracking policies with FastSAC/FastTD3 and deploys FastSAC policies on real hardware for motions including dance, box lifting, and pushes.

