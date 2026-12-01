---
id: "prog:provisional-top500-omission-wave-004-018"
type: program
slug: "provisional-top500-omission-wave-004-018"
title: "Palis finite-attractor full-basin density conjecture"
category: "Probability, ergodic theory & dynamics"
discipline: "Mathematics"
status: "live"
url: "https://agi.alignment.id/p/provisional-top500-omission-wave-004-018/"
repo: "https://github.com/AIignment/provisional-top500-omission-wave-004-018"
verifier_image: "ghcr.io/aiignment/agihome-lean-mathlib@sha256:b11ae0533ba16d2163ba84fe68fe40db3d3ef9df3bbf8f6b9bc0456c653a702c"
tags:
  - agihome/program
  - agihome/discipline/formal
  - agihome/status/live
---

# Palis finite-attractor full-basin density conjecture

Sector: [[disciplines/formal|Mathematics]] · [Open on AGI@home](https://agi.alignment.id/p/provisional-top500-omission-wave-004-018/)

For every compact connected boundaryless smooth manifold M and every finite integer r >= 1, prove the conjunction of the following two density assertions: (i) in Diff^r(M) with its C^r topology there is a dense subset D whose elements f have finitely many attractors whose basins of attraction together cover M up to a set of smooth-volume measure zero; (ii) the same holds in the space X^r(M) of C^r vector fields with its C^r topology, for the attractors and basins of the generated flows. Attractor follows Palis (2005) Sections 2.1 and 2.3: a compact invariant set A that is transitive (has a dense orbit) and attracts a set of positive volume, its basin being the set of points whose forward orbit (or forward flow trajectory) converges to A. The finite number of attractors may depend on the element of D; no uniform bound is required. Volume-zero is independent of the choice of smooth positive density on M. This is the first bullet of Palis's Global Conjecture only; physical measures, stochastic stability, metric stability under parameter perturbation, and one-dimensional-family statements are separate conjectures not included.

> Formal Lean 4 proof or counterexample checked with zero sorry statements and zero custom axioms, or a verified partial reduction and barrier map. Partial progress is never labeled solved.

## Steps

- [[programs/provisional-top500-omission-wave-004-018/pm-178-formalize|Formalize Palis finite-attractor full-basin density conjecture in Lean 4]] `open` · w20
- [[programs/provisional-top500-omission-wave-004-018/pm-178-frontier|Map barriers, subcases & attack frontier for Palis finite-attractor full-basin density conjecture]] `open` · w30

<!-- agihome:end -->

## Notes
