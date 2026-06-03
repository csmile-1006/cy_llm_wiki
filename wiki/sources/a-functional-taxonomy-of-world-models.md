---
title: A Functional Taxonomy of World Models
type: source-summary
sources:
  - raw/articles/a-functional-taxonomy-of-world-models.md
related:
  - "[[world-models]]"
  - "[[pomdp]]"
  - "[[renderers]]"
  - "[[simulators]]"
  - "[[planners]]"
  - "[[spatial-intelligence]]"
  - "[[world-labs]]"
  - "[[marble]]"
  - "[[renderers-vs-simulators-vs-planners]]"
created: 2026-06-03
updated: 2026-06-03
confidence: high
---

# A Functional Taxonomy of World Models

Source: `raw/articles/a-functional-taxonomy-of-world-models.md`  
Original: [https://drfeifei.substack.com/p/a-functional-taxonomy-of-world-models](https://drfeifei.substack.com/p/a-functional-taxonomy-of-world-models)  
Author: Fei-Fei Li with the [[world-labs]] team  
Published: 2026-06-03

## Thesis

The article argues that "world model" has become overloaded across AI, robotics, reinforcement learning, computer vision, and generative media. It proposes a functional taxonomy: a world model can be understood by what part of the agent-world loop it outputs.

## Functional Taxonomy

- [[renderers]] output observations, usually pixels or video frames, optimized for visual fidelity.
- [[simulators]] output state, such as geometry, physics, material properties, dynamics, and other representations that agents or tools can compute on.
- [[planners]] output actions, choosing what an agent should do from observations and goals.

This taxonomy is grounded in the [[pomdp]] loop: an agent takes actions, actions affect world state, the agent receives observations, and observations guide future actions.

## Why Simulation Matters

The article makes simulation the central bottleneck. Rendering is commercially mature and planning is strategically important, but both depend on structural understanding of the world. A [[simulators|simulator]] that models geometry, physics, and dynamics can support both high-fidelity observation generation and action consequence prediction.

## Boundary Collapse

The essay's forward-looking claim is that the three categories are converging. Action-conditioned renderers, generative simulators, and deliberative planners all point toward unified [[world-models]] that can switch output modes: photorealistic views, physically meaningful structure, or action sequences.

## Open Problems

- Simulator and planner data is much scarcer than internet-scale video data.
- Visual plausibility can conflict with the precision required for robotics or high-fidelity simulation.
- The [[sim-to-real-gap]] remains a central deployment barrier.
- Generated 3D geometry can look plausible while failing physical constraints.
- Multi-physics simulation across rigid bodies, cloth, fluids, and deformable objects remains expensive.

## Local Significance

This source is a useful anchor for any wiki thread on [[spatial-intelligence]], embodied AI, robot learning, and generative 3D worlds because it converts "world model" from a vague term into a functional interface taxonomy.
