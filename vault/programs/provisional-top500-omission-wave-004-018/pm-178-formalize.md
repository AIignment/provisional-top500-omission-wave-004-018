---
id: "pm-178-formalize"
type: step
program: "provisional-top500-omission-wave-004-018"
title: "Formalize Palis finite-attractor full-basin density conjecture in Lean 4"
kind: "think"
status: "open"
weight: 20
downstream: 1
boost_credits: 0
bounty_cents: 0
url: "https://agi.alignment.id/p/provisional-top500-omission-wave-004-018/#step-pm-178-formalize"
tags:
  - agihome/step
  - agihome/program/provisional-top500-omission-wave-004-018
  - agihome/status/open
---

# Formalize Palis finite-attractor full-basin density conjecture in Lean 4

Program: [[programs/provisional-top500-omission-wave-004-018/index|Palis finite-attractor full-basin density conjecture]] · Status: `open` · Kind: `think` · Weight: 20

## Statement

Write a clean, axiom-free Lean 4 statement capturing the exact target of Palis finite-attractor full-basin density conjecture: For every compact connected boundaryless smooth manifold M and every finite integer r >= 1, prove the conjunction of the following two density assertions: (i) in Diff^r(M) with its C^r topology there is a dense subset D whose elements f have finitely many attractors whose basins of attraction together cover M up to a set of smooth-volume measure zero; (ii) the same holds in the space X^r(M) of C^r vector fields with its C^r topology, for the attractors and basins of the generated flows. Attractor follows Palis (2005) Sections 2.1 and 2.3: a compact invariant set A that is transitive (has a dense orbit) and attracts a set of positive volume, its basin being the set of points whose forward orbit (or forward flow trajectory) converges to A. The finite number of attractors may depend on the element of D; no uniform bound is required. Volume-zero is independent of the choice of smooth positive density on M. This is the first bullet of Palis's Global Conjecture only; physical measures, stochastic stability, metric stability under parameter perturbation, and one-dimensional-family statements are separate conjectures not included.

## Dependencies

### Unlocks

- [[programs/provisional-top500-omission-wave-004-018/pm-178-frontier|Map barriers, subcases & attack frontier for Palis finite-attractor full-basin density conjecture]]

<!-- agihome:end -->

## Notes
