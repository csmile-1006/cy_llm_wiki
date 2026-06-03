---
      title: "Domain Randomization"
      type: concept
      sources:
        - raw/papers/arxiv-2512-01996-sim-to-real-humanoid-locomotion-15-minutes.md
- raw/papers/pdfs/arxiv-2512-01996-sim-to-real-humanoid-locomotion-15-minutes.pdf
      related:
        - "[[sim-to-real-gap]]"
- "[[simulators]]"
- "[[humanoid-control]]"
      created: 2026-06-03
      updated: 2026-06-03
      confidence: high
      ---

      # Domain Randomization


      Domain randomization trains policies across varied simulated conditions so deployment is less brittle when real hardware differs from the simulator.

      ## Humanoid Recipe

      The 15-minute humanoid paper uses randomization over rough terrain, push perturbations, action delay, PD gains, mass, friction, and center of mass. The key point is that strong randomization makes exploration and learning harder, so fast off-policy algorithms must be stabilized enough to handle it.

