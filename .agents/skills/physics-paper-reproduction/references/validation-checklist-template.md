# Validation Checklist Template

## Math Formatting Rule

If this artifact contains mathematics, write every symbol, inline expression, and display equation directly in Markdown LaTeX source. Inline math must appear between bare single-dollar delimiters, and display math must appear as bare double-dollar blocks. Never leave mathematical content in backticks, code spans, code fences, or other plain code-style text.

## Final Cross-Step Summary

- Steps attempted:
- Steps approved:
- Steps skipped:
- Validation modes used: `numerical`, `formalism-only`, or `mixed`
- Formalism-only steps:
- Numerical steps:

## Physics Consistency

- [ ] Units are consistent
- [ ] Limits behave as expected
- [ ] Symmetry expectations are preserved
- [ ] Sign conventions are explicit
- [ ] Relevant conservation laws or physical constraints checked

## Numerical Consistency

- If any steps were `formalism-only`, mark numerical-only checks for those steps as not applicable and skipped by design.
- Mark method-specific checks as not applicable with a reason when they do not apply to the chosen model or numerical method.
- [ ] N/A because one or more steps had no numerical implementation
- [ ] Grid or basis convergence checked
- [ ] Time-step and integration-interval sensitivity checked where applicable
- [ ] Cutoff sensitivity checked
- [ ] Tolerance sensitivity checked
- [ ] Iteration stability checked
- [ ] Sampling uncertainty and independent runs checked for stochastic methods
- [ ] Parameters, dependency versions, run commands, and random seeds recorded as applicable

## Paper Agreement

- If any steps were `formalism-only`, mark figure-reproduction items for those steps as not applicable and explain which analytic targets were checked instead.
- [ ] Central equations matched or discrepancy explained
- [ ] Target trends matched or discrepancy explained
- [ ] N/A because one or more steps stayed formalism-only and no figure reproduction was attempted for them
- [ ] Target figures matched qualitatively or quantitatively

## Major Mismatches

- Mismatch summary:
- Suspected cause:

## Remaining Limitations

- Remaining limitations:
- Follow-up needs:
