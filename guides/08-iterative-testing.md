# Iterative Agentic Testing Guide — Part 8

How to run the iterative-testing phase (`prompts/08-iterative-testing.md`), review its output, and decide what comes next. Written for the human directing the work.

## What this phase is

A **bounded** correction-and-extension loop driven entirely by Part 7's adjudication ledger. Each round: plan (no changes yet) → correct adjudicated test defects → reproduce suspected defects standalone → add tests for behaviors execution revealed as uncovered → re-execute → re-adjudicate → checkpoint. It ends on a stopping condition: nothing addressable left, only authorizations/product decisions left, or the iteration budget exhausted.

Two boundaries define the phase:

1. **Application business logic is never modified without a separate, explicit, per-defect authorization.** Confirmed defects are reported with proposed fixes; if you authorize a fix, the agent applies the minimal change, adds a regression test locked to the correct oracle, and records everything. There is no blanket "go ahead and fix things".
2. **No assertion is adjusted to obtain a pass.** The one forbidden move. An oracle may only change when adjudicated incorrect *and* re-derived from independent requirement evidence, or when the row is honestly reclassified to characterization with the product-decision register updated.

## Prerequisites

| Requirement | Notes |
|---|---|
| Part 7 outputs | The adjudication ledger and results CSV are the input contract — iteration without adjudication is red/green whack-a-mole. |
| Part 6 outputs | Generation rules, oracle semantics and gates govern all new/corrected tests. |
| Workflow configuration | `limits.max_iterations` (default 2) bounds the loop. |
| Authorizations on hand | Only if you intend to let the agent fix confirmed defects — otherwise everything is report-only. |
| Output location | Default `testing/08-iterative-testing/` inside the target repository. |

## Reviewing the outputs

1. **Trace every change.** Each correction-ledger row cites an adjudication entry. A change without a cause — especially an assertion change on a still-red test — is the phase's cardinal violation.
2. **Audit any oracle change.** It must show the new independent evidence (documentation, schema constraint, evident intent), or an honest reclassification to characterization. "We changed the expected value to what the app returns" is refuted-oracle laundering, and it voids the row.
3. **Check reproduction artifacts.** Standalone reproductions exist with commands and raw output; confirmations never rest on the defect-reproduction test alone.
4. **Verify regression handling under authorization.** Per-defect authorization recorded; minimal fix; regression test locked to the correct oracle (not to the fixed behavior); full-suite re-run showing no collateral migrations.
5. **Confirm the counts vocabulary.** `bug-classification.csv` keeps confirmed defects, hardening opportunities, product decisions and inconclusive items separate. A single merged "bugs found" number has broken the reporting rule.
6. **Confirm the stop.** The final summary names which stopping condition fired and what remains open. The loop must not end mid-iteration without a reason.

## Completion criteria

- [ ] Every test change traces to an adjudicated cause; no assertion adjusted merely to pass; oracle changes carry new independent evidence or an honest reclassification
- [ ] Standalone reproductions preserved; classification rules enforced (reproduction ≠ confirmation)
- [ ] New/regression tests follow Part 6 rules with new identifiers; static gates passed; batched re-execution with outcome-migration causes
- [ ] No application business logic modified without a recorded per-defect authorization; authorized fixes have regression tests
- [ ] A stopping condition fired; `bug-classification.csv` and the final iteration summary exist; the workflow state carries the checkpoint
- [ ] No values from other environments (including this workflow's pilot reports) appear anywhere

## After this phase

- The bug classification is the defect list of record for the final report (Part 11); confirmed defects with proposed fixes await your authorization outside the workflow.
- If coverage/mutation is enabled in the configuration, Part 9 runs next; its escaped-mutant findings feed back into this phase's extension rules.
- Otherwise the workflow proceeds to the final report.
