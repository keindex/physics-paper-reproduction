# Workspace Layout

## Math Formatting Rule

If this artifact contains mathematics, write every symbol, inline expression, and display equation directly in Markdown LaTeX source. Inline math must appear between bare single-dollar delimiters, and display math must appear as bare double-dollar blocks. Never leave mathematical content in backticks, code spans, code fences, or other plain code-style text.

## Required Structure

- `paper/`
- `notes/`
- `notes/steps/`
- `src/`
- `config/`
- `results/`
- `figures/`
- `validation/`
- `README.md`

## Initial Scaffold Before Execution

- `notes/reproduction-step-plan.md`
- `notes/physics-plan.md`

## Generated During Workflow

- `notes/steps/step-XX/` where `step-XX` matches the Step ID slug
- `notes/steps/step-XX/plan.md`
- `notes/steps/step-XX/derivation.md`
- `notes/steps/step-XX/pseudocode.md`
- `notes/steps/step-XX/report.md`
- `validation/reproduction-checklist.md`

## Directory Responsibilities

- `paper/`: paper PDF, bibliography, supplementary inputs
- `notes/`: `reproduction-step-plan.md`, `physics-plan.md`, and follow-up notes
- `notes/steps/`: grouped per-step folders named `step-XX/`; each folder contains `plan.md` and `report.md`, and also `derivation.md` for `formalism-only` steps or `pseudocode.md` for `code-allowed` steps
- `src/`: model, solver, observable, and plotting code in the selected language or toolchain when coding is allowed
- `config/`: parameter files and run settings
- `results/`: raw outputs, caches, and logs
- `figures/`: generated plots and comparison images
- `validation/`: final reproduction checklist and discrepancy notes
- `README.md`: paper-specific run instructions
