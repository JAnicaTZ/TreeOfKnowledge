# Development roadmap

This is a planning document, not a statement that the listed changes have been implemented. No Java files are changed by this roadmap.

## Current source observations

The following are directly visible in the checked-in source:

- The shared propositional variable set is `P`, `Q`, `R`, and `S` (`java/propCommon/UIStrings.java`).
- The parser’s listed binary operators are AND, OR, implication, and equivalence. There is no native XOR token/operator in that list (`java/propCommon/UIStrings.java`, `java/propCommon/FormulaTreeParser.java`).
- The minimization path contains output for `TAUTOLOGY` and `ANTITautology` (`java/propMinimization/MinimalneNormalneForme.java`). This is partial existing behavior; it is not a verified, shared three-state classification API. `PropAnalysisResult` does not expose a classification field.

## Prioritized work

| Item | Evidence/status | Next step |
|---|---|---|
| Tautology crash | **Unconfirmed.** The repository contains no reproducible formula, steps, stack trace, or regression test establishing the reported crash. This is not yet a confirmed defect. | Capture the exact formula, calculator, steps, expected and observed behavior, JDK/OS, and stack trace. Reproduce before changing code; add a regression test with any fix. |
| Expand to 5–6 propositional variables | **Current limit confirmed:** source declares only `P`–`S`. Expansion is planned, not implemented. | Trace the variable assumptions through parsing, UI, truth-table/evaluation, normal forms, and minimization. Extend consistently and test both five- and six-variable cases. |
| XOR | **Current operator-list limit confirmed:** XOR is not a native parser operator. Supporting it is a feature request, not a confirmed defect. | Choose and document input notation; define its precedence/associativity; test its truth table and equivalence to a formula over existing connectives. |
| `TAUTOLOGY` / `CONTRADICTION` / `CONTINGENT` classification | **Partial behavior confirmed:** the minimizer emits tautology and anti-tautology labels in separate paths. A unified three-way result and exhaustive behavior are not verified. | Define a single explicit classification over all truth assignments and test all three outcomes, including malformed/unsupported input handling. |

## Suggested acceptance checks

1. Keep the existing four-variable behavior unchanged while expanding support.
2. Verify each new operator or classification against truth-table examples, including boundary cases.
3. Keep parse errors distinct from logical classifications.
4. Record reproducible tests and update user-facing documentation only after implementation is verified.

The repository currently has no dedicated automated test suite. Until one is added, report exactly which manual checks were performed. Do not present proposed integrations or this roadmap as native TREE capabilities.
