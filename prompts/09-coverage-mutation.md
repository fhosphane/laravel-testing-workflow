# Coverage and Mutation Testing Prompt — Part 9: Measured Coverage, Targeted Improvement (Scenario B, conditional)

> Reusable, application-independent prompt for the optional measurement stage: discover which coverage and mutation tools the target's own dependency set already provides, measure code coverage of the full suite, identify important uncovered business logic, run mutation testing where a compatible tool already exists, analyze surviving mutants, and make targeted test improvements — all under the configuration's cost ceilings, and recording honest limitations instead of installing unavailable tools.
> Hand this entire file to any coding agent, together with the inputs below (or rely on the defaults).
> Expected duration: one to two sessions, bounded by the configured time ceilings.
> The part ends with the coverage/mutation report: what was measured, what was skipped and why, what improved, what remains open.

## Inputs

| Input | Meaning | Default if not provided |
|---|---|---|
| `TARGET_REPOSITORY` | Path to the application under test | The agent's current working directory |
| `OUTPUT_DIRECTORY` | Path where this part's reports are written | `TARGET_REPOSITORY/testing/09-coverage-mutation/` |
| `EXECUTION_REPORTS` / `ITERATION_REPORTS` | Part 7 (and Part 8, if run) outputs — the suite state to measure | `TARGET_REPOSITORY/testing/07-test-execution/` and `.../08-iterative-testing/` |
| `FUNCTIONAL_ANALYSIS_REPORTS` | Part 5 outputs — the functional-unit map and business invariants used to rank uncovered code | `TARGET_REPOSITORY/testing/05-functional-analysis/` |
| `ENVIRONMENT_REPORTS` | Phase 3 outputs — the verified isolated environment the measurements run in | `TARGET_REPOSITORY/testing/03-local-environment/` |
| `COVERAGE_ENABLED` / `MUTATION_ENABLED` | Whether each half runs | From the workflow configuration (`conditional_stages.coverage` / `conditional_stages.mutation`); a disabled half is skipped and recorded |
| `DEPENDENCY_INSTALLATION` | Whether any missing tool may be installed | From the workflow configuration (safe default `never`: record the limitation, install nothing) |
| `RUNTIME_CONSTRAINTS` | Commands the agent may execute | As Part 7: the verified isolated environment only; measurements inside it; no production contact; no dependency installation unless the policy explicitly allows and the approval gate is passed |

## Objective

You are a coding agent performing **Part 9 (coverage and mutation testing)** — an optional, conditional stage that turns the workflow's scenario-level claims into *measured* statements where the target's own tooling permits, and into honest limitations where it does not. You will not install anything by default, not build custom tooling, and not chase a coverage number: the purpose is to find **important uncovered business logic** and **weak assertions**, and to improve the tests that matter.

Explicit non-goals: no dependency installation when the policy forbids it (absence is recorded as a limitation — an expected outcome, not a failure); no custom coverage or mutation framework; no weakening of any oracle to raise a number; no claim that coverage or mutation results constitute correctness.

## Execution rules (non-negotiable)

1. **Prefer existing tooling; record limitations instead of installing.** Discovery determines what the target's own dependency set, lock file and environment image already provide. If a required driver or mutation tool is absent, incompatible with the locked versions, or cannot run in the isolated environment, record the limitation and what would be needed — and stop that half there. Installation happens only when the configuration explicitly allows it **and** the approval gate is passed.
2. **Coverage is measured, never estimated.** No coverage percentages except from the driver's own raw output, preserved. Scenario-level "coverage" from Part 5 remains vocabulary-separated from measured code coverage everywhere.
3. **Ceilings are binding.** The configuration's time ceilings (`limits.coverage_time_ceiling_minutes` / `limits.mutation_time_ceiling_minutes`) stop the work; a partial measurement is recorded as partial, with the reached scope named. Never silently narrow the scope to fit the ceiling.
4. **Improvements strengthen, never weaken.** Every test improvement either strengthens an existing oracle (without changing its class semantics) or adds a new row under the Part 8 extension rules with a new identifier. A change that raises a percentage while asserting nothing new is not an improvement.
5. **Mutants are research instruments.** Surviving mutants classify assertion weakness and uncovered behavior; mutation results never become application findings, and controlled mutation of application code belongs exclusively to Part 10 in its disposable worktree.
6. **Raw evidence preserved** for every measurement run, exactly as in Part 7.

## Procedure

### Step 1 — Tool discovery → `tool-discovery.md`

From the target's own dependency manifest, lock file, CI pipeline and verified environment: which coverage driver is actually available in the environment (a driver extension present in the runtime, or the runner's own driver support), which report formats it produces, and whether a mutation-testing tool is already part of the dependency set (or bundled capability of the framework) at versions compatible with the locked set. Verify bootstrap requirements against the isolated environment. Record availability, versions, provenance and the verdict per tool: *available*, *incompatible (reason)*, *absent (limitation recorded)*. **Do not install anything** unless the policy allows and the approval gate is passed.

### Step 2 — Coverage measurement (if enabled and a driver exists) → `coverage/`

Run the **full suite** (original tests plus the corrected generated suite) under the driver inside the verified environment. Preserve the raw driver output. Record wall time and the ceiling margin. Scope the analysis to application code under test; state engine and configuration constraints that shaped the measurement. If the ceiling is exceeded, stop and record the partial measurement honestly.

### Step 3 — Uncovered business logic → `uncovered-business-logic.md`

Map the measured coverage onto the Part 5 functional-unit map and business invariants. Rank uncovered areas by importance — critical functional behavior, database integrity, authorization, transactions and rollback first — and keep three categories strictly separate: uncovered but already backlogged/deferred (with the deferral reference), uncovered and never analyzed (a Part 5 gap — recorded, not silently backfilled), and covered-but-weakly-asserted (the mutation half's primary food). The output is a short ranked list of the *important* gaps, not an exhaustive line-level dump.

### Step 4 — Mutation testing (if enabled and a compatible tool exists) → `mutation/`

Bound the scope to the highest-risk units from Step 3 (the configuration's ceiling applies). Run the target's own mutation tool under its own defaults inside the verified environment; preserve raw output. If no compatible tool exists, `mutation/` contains only the recorded limitation and the half is skipped honestly. Mutants are applied by the tool to application code **inside the isolated, disposable test environment only**, and never committed anywhere.

### Step 5 — Surviving-mutant analysis → `surviving-mutants.md`

Classify every surviving mutant: **equivalent or semantically unknowable** (no test can kill it), **uncovered boundary** (the code is uncovered — feeds Step 3), **weak assertion** (the code is covered but the oracle is too shallow — the most valuable class), **genuinely missed behavior** (a scenario the analysis never found). Counts per class; never a raw "mutation score" without the classification behind it.

### Step 6 — Targeted test improvements → `improvements/`

For each actionable surviving mutant and important uncovered area: strengthen the existing test's oracle (keeping its class semantics), or append new rows under the Part 8 extension rules (new identifiers, predetermined oracles, static gates, batched re-execution). Re-run the affected scope; record the before/after measured delta and the concrete assertion that changed. Stop at the ceilings.

### Step 7 — Report → `coverage-mutation-report.md`

What was measured and what was skipped, each with its reason (disabled by configuration, tool absent, ceiling reached); measured costs; coverage tables referencing the raw driver output; mutation results per scope with the survivor classification; improvements made with their measured deltas; remaining gaps and the recommendation for which (if any) justify another Part 8 round. Update the workflow state's checkpoint.

## Stop condition

The part is complete when the report exists with every skipped half explained by a recorded reason, every measurement traceable to preserved raw output, and every improvement carrying its before/after evidence. The final report (Part 11) consolidates the results.
