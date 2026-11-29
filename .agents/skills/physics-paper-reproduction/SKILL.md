---
name: physics-paper-reproduction
description: Reproduce computational results from physics papers by connecting governing equations to runnable, validated code. Use for re-derivation, numerical implementation, and figure or benchmark reproduction across physics fields when a gated, stepwise workflow is needed.
---

# Physics Paper Computational Reproduction

## Overview

Use this skill to reproduce a physics paper's calculations and computational results as a controlled workflow. The goal is to keep a clear chain from source material to current-step physics contract to runnable code and validation, while preventing premature coding and hidden assumptions.

Before any coding, the workflow must produce a reader-facing Markdown physics plan that captures the physical principle, calculation procedure, and key ingredients for the current reproduction target.

## Scope And Method Selection

Apply this workflow to classical and quantum physics, continuum and discrete models, and deterministic or stochastic calculations. Select the paper's governing formulation, such as equations of motion, field or conservation equations, a Hamiltonian or action, or a kinetic or stochastic model.

- Identify the target equation, figure, table, or benchmark and its source, comparison metric, and required accuracy.
- Preserve the paper's or user's chosen programming language and toolchain when suitable; select dependencies for the current step rather than requiring Python.
- Choose relevant validation checks using `references/validation-checklist-template.md`. Distinguish physical agreement with the paper from numerical convergence and statistical uncertainty.

## Hard Gates

- Before step work begins, record one `authoritative notation source`.
- Every reader-facing Markdown artifact created by this workflow must write every mathematical symbol, inline expression, and display equation directly in compilable Markdown LaTeX source.
- Inline math must appear between bare single-dollar delimiters, and display math must appear as bare double-dollar blocks.
- Never leave mathematical content in backticks, code spans, code fences, or other plain code-style text.
- Do not execute any step before `notes/steps/step-XX/plan.md` exists.
- Do not execute any step before the user has approved that step's `plan.md`.
- Do not write code for any `code-allowed` step before `notes/steps/step-XX/pseudocode.md` exists.
- Do not write code for any `code-allowed` step before the user has reviewed that step's `pseudocode.md`.
- Do not advance beyond a `formalism-only` step before the user has reviewed that step's `derivation.md`.
- Do not let user-facing artifacts drift away from the authoritative notation source unless the user explicitly overrides it.
- Do not change step scope after `plan.md` approval without revising and re-approving `plan.md`.
- Before any code is written, `notes/physics-plan.md` must explicitly record the physical principle, calculation procedure, and key ingredients for the current target.
- Before any paper analysis, verify the paper files, PDF-reading method, and the runtimes, compilers, and dependencies required for the current step.
- If any required tool or dependency is missing, stop and ask the user before installing anything.
- Do not write solver or plotting code when the current step is `formalism-only`.
- Do not implement anything beyond the current step from `notes/reproduction-step-plan.md`.
- Do not advance to the next step until the user has approved or explicitly skipped the current one.
- Do not implement a step while implementation-blocking ambiguity remains unresolved.

## Required Artifacts

- `notes/reproduction-step-plan.md`
- `notes/physics-plan.md`
- `notes/steps/step-XX/plan.md`
- `notes/steps/step-XX/derivation.md` for `formalism-only` steps
- `notes/steps/step-XX/pseudocode.md` for `code-allowed` steps
- `notes/steps/step-XX/report.md`
- `validation/reproduction-checklist.md`

## Workflow

1. Create the per-paper workspace using `references/workspace-layout.md`.
2. Run the dependency preflight using `references/tool-dependency-checklist.md`.
3. If any required tool or dependency is missing, stop and ask the user before installing anything.
4. Assess local feasibility using `references/feasibility-assessment-template.md`.
5. Record the authoritative notation source, physical principle, calculation procedure, and key ingredients in `notes/physics-plan.md`.
6. Create `notes/reproduction-step-plan.md`.
7. Select the current step only.
8. Create `notes/steps/step-XX/plan.md` using `references/step-plan-template.md`.
9. Get user approval of `plan.md` before any execution for that step.
10. If the step is `formalism-only`, execute the analytical step and write `notes/steps/step-XX/derivation.md`.
11. If the step is `formalism-only`, get user review of `notes/steps/step-XX/derivation.md` before writing `notes/steps/step-XX/report.md` or asking for the next-step decision.
12. If the step is `code-allowed`, write `notes/steps/step-XX/pseudocode.md` and get user review before any code is written.
13. If the step is `code-allowed`, execute the coding work for the current step only.
14. Write `notes/steps/step-XX/report.md`.
15. Ask the user for the next-step decision before advancing.
16. After all steps are handled, write `validation/reproduction-checklist.md`.

## Execution semantics

- `formalism-only`: execution means analytical work only. It must produce `derivation.md` and must not include solver or plotting code.
- `code-allowed`: execution means coding only after `pseudocode.md` has been reviewed, and only within the approved step boundary.

## Step State Meanings

- `approved` means the user has explicitly accepted the relevant artifact for progression.
- `reviewed` means the user has inspected the relevant artifact and did not request changes that block the next phase.
- `explicitly skipped` means the user has intentionally authorized bypassing that phase or step.
- Record the user's decision in `notes/reproduction-step-plan.md` before advancing.

## Stop Conditions

- a required tool or dependency is missing
- installation is needed
- an unresolved issue could change the governing formalism
- an unresolved issue could change the parameter mapping
- an unresolved issue could change the benchmark target
- an unresolved issue could change the numerical setup
- the feasibility assessment forces a target change the user has not approved
- a mismatch is found and its category or implication is not yet understood well enough to judge advancement
