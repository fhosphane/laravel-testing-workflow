# Test Execution Guide — Part 7

How to run the test-execution phase (`prompts/07-test-execution.md`), review its output, and decide what comes next. Written for the human directing the work; the prompt is written for the agent. Everything here is application-independent.

## What this phase is

The first runtime execution of the generated suite, in the verified isolated environment, under a strict order: **baseline first** (the original suite must reproduce its recorded baseline before anything new runs), **transfer unchanged** (checksummed, no fixes), **one unchanged primary run whose evidence is frozen before anything else happens**, then **adjudication** of every non-passing case under the Part 6 protocol — never a quick judgment. Conditional on the configuration, the second-engine preflight, the concurrency positive control and the race battery follow, each behind its safety gates.

The phase **modifies nothing**: no generated test, no application file, no oracle. Corrections belong to Part 8. Its product is runtime evidence plus a complete adjudication ledger.

## Prerequisites

| Requirement | Notes |
|---|---|
| Verified isolated environment | Phase 3 outputs — the part executes only there, using its recorded run pattern. |
| Baseline of record | Phase 4 outputs — the baseline must reproduce; a divergent baseline blocks everything. |
| Part 6 handoff | The unified manifest, oracle/outcome semantics, adjudication protocol and execution-blocker register are the input contract. |
| Part 5 candidate registry | Needed by the adjudication sub-part. |
| Concurrency decision | The second-engine and race sub-parts run only when the workflow configuration enables them. |
| A coding agent | Capable of running the target's own test command inside the verified environment. |
| Output location | Default `testing/07-test-execution/` inside the target repository. |

## Invoking the prompt

1. Fill the inputs (or accept the defaults); the only real decisions are `EXECUTION_SCOPE` and `CONCURRENCY_ENABLED`.
2. Give the prompt to the agent as a single message, or reference it by path.
3. Do **not** tell the agent what results you expect. No "most tests should pass", no expected defect counts.
4. Do **not** authorize test fixes during this phase — a red test is a finding to adjudicate, not a bug in the run.

## Reviewing the outputs

1. **Baseline reproduction first.** Confirm the revalidation sub-part shows an identical baseline before any generated test was transferred. If the baseline did not reproduce, everything after it is void.
2. **First-run preservation.** Confirm the primary run's raw logs and machine-readable results exist under `02-initial-execution/raw/` and predate everything else. Any sign that a test was edited before or during the primary run invalidates the phase.
3. **Class-separated counts.** Normative, defect-reproduction, characterization and overlays reported separately; declarations and expanded cases counted separately; no raw "passing" figure. A summary that says "mostly green" has broken the reporting rule.
4. **Adjudication depth.** Spot-check the ledger: each non-passing case shows all five protocol steps with evidence references, and exactly one final category. Watch for the classic misattributions: a short-circuit response read as a candidate verdict (execution path not reached); a reproduced defect read as a *confirmed* defect without independent requirement evidence; an environment gap read as an application defect.
5. **Prediction reconciliation.** The honest accuracy statement should exist and be unflattering somewhere — wrong predictions are findings, not embarrassments to hide.
6. **Concurrency wording.** "No reproduction in N valid attempts" verbatim; below-target runs inconclusive; the positive control run before any race row; preflight items recorded as run evidence, not assumptions; no credential values anywhere.
7. **Integrity.** Transferred files hash-verified at transfer and after execution; `git status` shows only the expected scope.

## Common execution findings and their correct handling

All observed in validation of this workflow's earlier sub-parts; reusable, not theoretical:

| Observation | Correct interpretation |
|---|---|
| A test fails because a stale in-memory user instance carried an old role, so the intended authorization boundary was never exercised | Execution path not reached — a test implementation defect, not an application verdict |
| A defect-reproduction test's predicted behavior reproduces, but its final assertion is arithmetically wrong | Both things are true: the candidate is reproduced, the oracle is incorrect — adjudicate as incorrect oracle and hand the row to Part 8; do not let the reproduction masquerade as a clean pass or the oracle error as an application defect |
| A test fails because an ambient environment variable overrides a configuration default the oracle assumed | Environment failure — record it; the case is unadjudicated until re-run under the isolated environment's own variable set |
| A defect-reproduction test fails, and the investigation reveals a deeper as-built fact (e.g. a protection is inert application-wide) | Failing does not automatically refute the candidate — re-weigh the candidate against the narrower prediction and record the reasoning |
| A discovery count differs from the static manifest | Reconcile declarations vs expanded cases first; only a residual discrepancy is a finding |
| A stopped second-engine container from an earlier phase | Deliberately left stopped by the revalidation sub-part and recorded — restarting it belongs to the preflight sub-part, behind its approval gate |

## Completion criteria

- [ ] Baseline reproduced identically; transfer checksummed; runtime discovery reconciled; isolation verified
- [ ] Primary run executed unchanged with raw evidence preserved before anything else; class-separated counts from machine-readable results; prediction reconciliation CSV present
- [ ] Every non-passing case adjudicated with all five protocol steps and exactly one final category; reproductions separated from confirmations; product decisions routed to the register
- [ ] Conditional sub-parts either executed behind their gates (preflight recorded, positive control green, race ledgers with verbatim wording) or skipped with the configuration reason
- [ ] Execution summary and case-level results CSV exist; integrity verified; nothing modified
- [ ] No values from other environments (including this workflow's pilot reports) appear anywhere

## After this phase

- Review `07-execution-summary/execution-results.csv` and the adjudication ledger: they are the contract for Part 8.
- Confirmed application defects go to the defect list with proposed fixes — fixes are applied only under a separate explicit authorization.
- Test implementation defects, incorrect oracles and environment failures go to Part 8's correction plan.
- Coverage and mutation measurement (Part 9) run only if the configuration enables them.
