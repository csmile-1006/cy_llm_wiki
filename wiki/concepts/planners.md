---
title: Planners
type: concept
sources:
  - raw/articles/a-functional-taxonomy-of-world-models.md
related:
  - "[[world-models]]"
  - "[[pomdp]]"
  - "[[renderers]]"
  - "[[simulators]]"
created: 2026-06-03
updated: 2026-06-03
confidence: high
---

# Planners

Planners are world models whose functional output is action. Given observations and goals, a planner chooses what an agent should do next.

## Role In The Loop

Planners close the perception-action loop. They are the inverse of [[renderers]] in this taxonomy: renderers map actions or prompts into observations, while planners map observations and goals into actions.

## Current Status

Planning is strategically important for robotics and embodied AI, but many impressive demonstrations remain constrained by narrow settings, short horizons, and limited validation in real deployment environments.

## Learned Robot Policies

In the world-model taxonomy, learned RL policies are a form of planner because they output actions. The fast off-policy RL papers connect [[planners]] to [[simulators]] by using simulation to produce the experience needed to train action-producing humanoid-control policies.
