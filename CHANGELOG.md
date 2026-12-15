# Changelog

All notable changes to `erdos-142-planar-notch-obstruction` are recorded here. Format follows Keep a Changelog and Semantic Versioning (`VERSION`).

## [Unreleased]

## [1.0.0] - 2026-12-15

### Added
- Complete Lean 4 formalization (`leanprover/lean4:v4.37.0-rc1`, `autoImplicit = false`, `relaxedAutoImplicit = false`) discharging all headline theorems with zero `sorry`, zero `admit`, zero `native_decide`, and zero custom axioms (`[propext, Classical.choice, Quot.sound]`).
- Palomar-ready isolated challenge/solution layout (`PalomarChallenge.lean`, `PalomarSolution.lean`, `NonVacuity.lean`, `VerifyAxioms.lean`, `comparator.json`, `formalization.yaml`, `STATEMENT_FIDELITY.md`).
- Three adversarial negative controls (`Falsify/*.lean`) verified to fail Lean 4 elaboration.
- Independent exact-arithmetic Python verifier (`scripts/verify_suite2.py`) requiring standard library only.
- Publication-ready AMS-LaTeX white paper (`paper/Donahue_2026_planar_notch_obstruction.tex` and compiled `paper/Donahue_2026_planar_notch_obstruction.pdf`, SHA-256 `9659cfc08758c302a0dca4495b9b530f281c53153f5c40fb3f194a19c7352c3e`).
- Full Build Standard v1.2.0 fundamentals, agent entry points (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `.cursor/rules/build-standard.mdc`, `llms.txt`, `llms-full.txt`), task runner (`tasks.py` and `justfile`), informational CI (`.github/workflows/ci.yml`), and SHA-256 checksum manifest (`SHA256SUMS.txt`).
