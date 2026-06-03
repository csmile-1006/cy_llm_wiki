---
title: Renderers
type: concept
sources:
  - raw/articles/a-functional-taxonomy-of-world-models.md
related:
  - "[[world-models]]"
  - "[[simulators]]"
  - "[[planners]]"
  - "[[renderers-vs-simulators-vs-planners]]"
created: 2026-06-03
updated: 2026-06-03
confidence: high
---

# Renderers

Renderers are world models whose functional output is observation: images, video frames, or other sensory surfaces. Their main quality criterion is visual fidelity.

## Strength

Renderers are commercially mature because image and video generation have abundant training data and direct human-facing value.

## Limitation

A renderer can produce convincing pixels without maintaining a physically or geometrically valid state. Visual plausibility is not the same as structural correctness.

## Relation

Renderers are one corner of [[world-models]]. They may converge with [[simulators]] when generated scenes include editable geometry, collision meshes, or other computable structure.
