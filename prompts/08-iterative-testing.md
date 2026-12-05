# Iterative Agentic Testing Prompt — Part 8: Runtime-Feedback-Driven Correction and Extension (Scenario B)

> Reusable, application-independent prompt for the bounded iteration loop after the first execution: correct adjudicated test defects without weakening anything, reproduce suspected defects through the application's real entry points, add tests for behaviors the runtime revealed as uncovered, add regression tests where fixes are separately authorized, re-execute, and deliver the final evidence-based bug classification — with fixed iteration limits and explicit stopping conditions.
> Hand this entire file to any coding agent, together with the inputs below (or rely on the defaults).
> Expected duration: one session per iteration round (most targets need one or two).
> The part ends when a stopping condition fires: no addressable failures remain, the iteration budget is exhausted, or everything left requires an authorization or product decision. Application business logic is never modified here without a separate explicit authorization.

## Inputs

| Input | Meaning | Default if not provided |
|---|---|---|
| `TARGET_REPOSITORY` | Path to the application under test | The agent's current working directory |
| `OUTPUT_DIRECTORY` | Path where this part's reports are written | `TARGET_REPOSITORY/testing/08-iterative-testing/` (one sub-directory per iteration) |
| `EXECUTION_REPORTS` | Part 7 outputs — the adjudication ledger and case-level results CSV (the input contract of record) | `TARGET_REPOSITORY/testing/07-test-execution/`. Required: iteration is driven by adjudicated causes, never by raw red/green. |
| `GENERATION_REPORTS` | Part 6 outputs — generation rules, oracle/outcome semantics, organization, quality gates | `TARGET_REPOSITORY/testing/06-test-generation/`. New and corrected tests follow these unchanged. |
| `FUNCTIONAL_ANALYSIS_REPORTS` | Part 5 outputs — candidate registry, product-decision register, backlog | `TARGET_REPOSITORY/testing/05-functional-analysis/` |
| `MAX_ITERATIONS` | Correction/extension rounds after the first execution | From the workflow configuration (`limits.max_iterations`; safe default 2) |
| `RUNTIME_CONSTRAINTS` | Commands the agent may execute | As Part 7: the verified isolated environment only; no production contact; no dependency installation; application source modifications only under a separate explicit per-defect authorization recorded in the workflow state |

## Objective

You are a coding agent performing **Part 8 (iterative agentic testing)**. Part 7 handed you an adjudication ledger: test implementation defects, incorrect oracles, environment failures, reproduced-but-unconfirmed candidates, and open inconclusive rows. You will run a bounded loop — plan, correct, reproduce, extend, re-execute, re-adjudicate, checkpoint — until a stopping condition fires, and end with the final evidence-based classification of every bug candidate. The loop is *feedback-driven*: every change to a test traces to an adjudicated cause; nothing changes because a test is inconveniently red.

Explicit non-goals: **no application business logic modification without a separate explicit per-defect authorization** (defects are reported with proposed fixes and never fixed inside the loop otherwise); **no repeated assertion modification to obtain passing tests** — that is the one forbidden move; no new tooling; no renumbering of existing scenario or candidate identifiers.

## Execution rules (non-negotiable)

1. **Every test change traces to an adjudicated cause.** The correction ledger records, per change: the ledger entry it answers, the file, the diff, and the re-execution that validates it. A change with no adjudicated cause is forbidden.
2. **Oracle changes need new independent evidence.** An oracle adjudicated incorrect is re-derived from independent requirement evidence (documentation, schema constraints, evident intent) with the derivation recorded — or the row is reclassified (typically normative → characterization) with the product-decision register updated. **Never** copy observed runtime behavior into a normative oracle. **Never** adjust an assertion because the test keeps failing.
3. **Bounded self-correction.** Two correction attempts on the same test without an outcome change stop that row: it is marked inconclusive-open with the attempts recorded. Low-value repeated investigation is a stop, not a failure of effort.
4. **Reproductions are standalone evidence.** A suspected defect is reproduced through the application's real entry point (HTTP or console) in a minimal standalone script preserved as its own artifact; classification follows Part 7's rules (reproduction plus independent requirement evidence for a confirmed functional defect).
5. **New tests follow Part 6 unchanged.** New rows get new identifiers (existing ones are never renumbered), predetermined oracles, the correct test class, the target's own conventions, and pass the same static gates before execution. Related rows are batched — one re-execution per batch, not per-test churn.
6. **Regression tests only for authorized fixes.** If (and only if) the user separately authorizes fixing a confirmed defect: apply the minimal fix, add a regression test locked to the correct oracle, re-run the affected scope plus the full generated suite, and record the authorization, the diff and the outcome migration in the ledger. The authorization is per-defect, never blanket.
7. **Re-execution discipline.** After each correction batch: affected groups first, then the full generated suite, compared case-by-case against the previous round's results CSV. Every outcome migration (red→green, green→red) carries a cause. Per-class verdict lines every round; diagnostics never summed into primary counts.
8. **Checkpoint every round.** Each iteration ends with a concise summary written to the output directory and to the workflow state (verdicts, counts of record, open items), so a new session can resume without re-reading raw evidence.

## Procedure

### Step 0 — Iteration plan (before any change)

Read the adjudication ledger and the results CSV. Group the non-passing cases by cause class: test corrections, oracle re-derivations, environment items (usually already resolved in Part 7), candidate reproductions needing stronger evidence, uncovered behaviors to extend, regression rows pending authorization. Write `iteration-plan.md` with the batch order and the budget statement. **No file is changed in this step.**

### Step 1 — Correction round

Apply the minimal, oracle-preserving fixes for adjudicated test implementation defects (fixture gaps, stale-instance traps, mechanism corrections, arithmetic oracle errors re-derived from independent evidence). Record every change in `corrections-ledger.csv`. Lint or statically check only where the suite's own conventions require it — the re-execution is the real validation.

### Step 2 — Reproduction round

For each promoted or reproduced candidate whose evidence Part 7 flagged as incomplete: write and run the minimal standalone reproduction through the real entry point in the isolated environment; preserve command, raw output and artifacts; record the classification outcome under the Part 7 rules.

### Step 3 — Extension round

For behaviors that execution revealed as uncovered or under-asserted (and for escaped mutants, if Part 9 already ran and fed rows back): append new backlog rows with new identifiers under the Part 6 rules, generate the tests, statically gate them, and add them to the batch's re-execution scope. Batch related rows; do not exceed the iteration's planned scope — leftover ideas go to the backlog, not into an unplanned round.

### Step 4 — Re-execution round

Run the batch: affected groups, then the full generated suite. Compare case-by-case against the previous results CSV; record migrations and their causes; update the per-class verdict lines. Integrity verification as in Part 7 (hashes, `git status` scope).

### Step 5 — Re-adjudication

Any new or changed outcome goes through the Part 7 protocol before it counts. A corrected test that now passes was a test defect; a corrected test that still fails with the same mechanism is candidate evidence; an unchanged failure after two attempts stops the row as inconclusive-open.

### Step 6 — Classification update

Update the candidate registry with the final evidence-based status per candidate: **confirmed functional defect** (reproduction + independent requirement evidence; proposed fix attached, applied only under separate authorization), **refuted** (with the refuting evidence), **security-hardening opportunity**, **ambiguous product requirement** (register updated), **inconclusive-open** (attempts recorded). Deliver `bug-classification.csv` — confirmed defects, hardening opportunities and product decisions are separate counts, never merged into one "defects found" figure.

### Step 7 — Iteration checkpoint and stop check

Write `iteration-NN-summary.md` and update the workflow state. Then check the stopping conditions, in order:

1. No adjudication-addressable failures remain → stop (success).
2. Every remaining item requires an authorization or a product decision → stop and list exactly those items.
3. The iteration budget (`MAX_ITERATIONS`) is exhausted → stop, with the remaining work listed in the state.
4. Otherwise → next iteration from Step 0's updated plan.

The part's final deliverable is `iteration-final-summary.md`: the consolidated correction ledger, the final classification CSV, the per-round outcome migrations, and the honest statement of what remains open and why.

## Stop condition

The part is complete when a stopping condition has fired and the final summary and bug classification exist. Coverage and mutation measurement (Part 9) may follow when enabled; the final report (Part 11) consolidates everything.
