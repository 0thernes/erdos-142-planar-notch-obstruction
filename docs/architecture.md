# Architecture (`erdos-142-planar-notch-obstruction`)

## Overview

Lean 4.37.0-rc1 + Mathlib formalization and AMS-LaTeX paper proving all-beta (1/12, 1/8] planar notched-domain midpoint-potential impossibility and exponential Lebesgue-outer-measure arbitrary-deletion lower bounds.

## Verification & Proof Pipeline

```mermaid
flowchart LR
    C["PalomarChallenge.lean (statement surface)"] -. "signature match" .- S["PalomarSolution.lean (zero-sorry proofs)"]
    M["Core Lean Modules"] --> S
    S --> A["VerifyAxioms.lean + AXIOMS.txt"]
    S --> K["leanchecker (kernel re-check)"]
    S --> N["NonVacuity.lean (concrete instances)"]
    F["Falsify/*.lean (3 negative controls)"] --> V["scripts/verify_suite2.py (--check-lean)"]
    A --> V
    K --> V
    V --> H["SHA256SUMS.txt + tasks.py audit"]
    P["paper/Donahue_2026_planar_notch_obstruction.tex"] --> PDF["paper/Donahue_2026_planar_notch_obstruction.pdf"]
```

## Module Structure

- `PlanarNotch/Defs.lean` — Planar notched domain $R_\beta = L_\beta \cup H_\beta \cup N_\beta$, midpoint-potential predicate, `chainLen`, and uniform-gap retained set `UniformRetained`.
- `PlanarNotch/Core.lean` — Barycentric midpoint-tree construction (`baryTreeList`) and exponential doubling amplification on the 13-point gadget.
- `PlanarNotch/UniformGap.lean` — Proof of Theorems 1–2 (`all_beta_uniform_gap_exponential`, `all_beta_full_domain_impossibility`) for every real $\beta \in (1/12, 1/8]$.
- `PlanarNotch/FiniteGrid.lean` — Explicit finite dyadic grid witness $F \subset D\mathbb{Z}^2$, containment of $F + U_\eta \subseteq R_\beta$, and disjoint translate footprints (Theorem 3).
- `PlanarNotch/MeasureBridge.lean` — Measure-theoretic pigeonhole bridge over Mathlib's 2D Lebesgue outer measure `MeasureTheory.volume` with zero measurability assumption on $S$ or $f$ (Theorem 4).
- `PalomarChallenge.lean` / `PalomarSolution.lean` / `NonVacuity.lean` / `VerifyAxioms.lean` — Isolated Palomar challenge, disjoint proof discharge, non-vacuity witnesses, and axiom audit.
- `Falsify/{BadBetaAtTwelfth,BadBetaAboveEighth,BadBound}.lean` — Three adversarial negative controls.


## Design Boundaries

- `PalomarSolution.lean` never imports `PalomarChallenge.lean`, preventing circular proof discharge.
- Both `autoImplicit = false` and `relaxedAutoImplicit = false` are enforced in `lakefile.toml`.
- All mathematical claims are explicitly tracked in [CLAIMS.md](../CLAIMS.md) with runnable checks and concrete refutation conditions; boundaries are recorded in [LIMITATIONS.md](../LIMITATIONS.md).
