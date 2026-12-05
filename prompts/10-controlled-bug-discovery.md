# Controlled Bug Discovery Evaluation Prompt — Part 10: Research and Benchmarking (optional, approval-gated)

> Reusable, application-independent prompt for the **optional research stage**: inject controlled, documented mutations into a disposable isolated worktree of the application, run the workflow's own test suite against each mutant, and measure what the methodology detects. This evaluates the *testing methodology*, never the application. It is never executed during ordinary application testing.
> Two independent gates must both open before this prompt runs: the workflow configuration sets `conditional_stages.controlled_bug_discovery: true`, **and** the user has given an explicit approval recorded in the workflow state.
> Expected duration: one session for the catalog, one to two for the execution loop.

## Inputs

| Input | Meaning | Default if not provided |
|---|---|---|
| `TARGET_REPOSITORY` | Path to the application whose *methodology coverage* is being evaluated | The agent's current working directory |
| `OUTPUT_DIRECTORY` | Path where this part's reports are written | `TARGET_REPOSITORY/testing/10-controlled-bug-discovery/` |
| `WORKFLOW_TEST_ASSETS` | The completed workflow's tests and results (at minimum Part 7's suite state; ideally Part 8's corrected suite) | Discovered from the prior parts' artifact references |
| `FUNCTIONAL_ANALYSIS_REPORTS` | Part 5 outputs — the defect classes hunted, used to design realistic mutations | `TARGET_REPOSITORY/testing/05-functional-analysis/` |
| `MUTATION_CATALOG_SIZE` | Approximate number of controlled mutants | Bounded by the session budget; every mutant must be individually justifiable |
| `RUNTIME_CONSTRAINTS` | Commands the agent may execute | The verified isolated environment only; mutations applied **only inside the disposable worktree**; no production contact; no dependency installation; the disposable worktree is discarded at the end |

## Objective

You are a coding agent performing **Part 10 (controlled bug discovery evaluation)** — a benchmarking experiment on the testing methodology itself. You will create a disposable isolated worktree, construct a catalog of controlled mutations modeled on the defect classes the workflow hunts, apply them **one at a time, only in the disposable worktree**, run the workflow's tests against each, and measure detection. The results say how good the *tests and the method* are at catching known defects; they say nothing about the application, and nothing produced here may ever be cited as an application finding.

Explicit non-goals: **never run this stage as part of ordinary application testing**; never mutate the real worktree; never mutate test files; never run two mutants simultaneously; never let controlled-mutation artifacts enter the application's real defect records; never present detection rates as application quality.

## Execution rules (non-negotiable)

1. **Two gates before anything.** The configuration flag is set **and** an explicit approval is recorded in the workflow state. If either is absent, stop and report — do not "just prepare" the catalog in the real worktree.
2. **Disposable worktree only.** All mutations happen in a worktree created for this purpose, isolated from the target's working tree. Every mutation is recorded as a diff and reverted after its measurement. The worktree is verified clean and discarded at the end; no mutation survives the part.
3. **Controlled mutations are kept strictly separate from real defects.** All artifacts live under this part's output directory, labeled as controlled-mutation research in every file. The application's defect ledgers, candidate registries and bug classifications are **read-only inputs** here and are never edited by this part.
4. **One mutant at a time.** Apply, measure, revert, verify clean — then the next. Detection is attributed to specific test rows, recorded per mutant.
5. **Realistic and bounded.** Mutations model the defect classes the workflow actually hunts (from Part 5's hunting passes): boundary off-by-one, missing authorization check, non-transactional multi-write, check-then-act race, cascade omission, validation gap, incorrect aggregation. Each mutant is individually justifiable, reversible, and small. No mutant count targets, no filler.

## Procedure

### Step 1 — Setup and isolation verification → `setup/`

Create the disposable worktree (the approval covers this); record its identity and the source commit; verify it is isolated from the working tree; verify the workflow's test suite runs against it inside the verified environment before any mutation (a clean detection baseline).

### Step 2 — Mutation catalog → `mutation-catalog.csv`

One row per planned mutant: identifier, target `file:line`, the applied diff, the defect class it models, the expected-detectable behavior, and the workflow test row(s) that *should* detect it (from the Part 5/Part 6 traceability). Every mutant is designed against the application's real code — never copied from another environment's catalog.

### Step 3 — Execution loop → `detection-ledger.csv`

Per mutant: apply in the disposable worktree; run the **relevant test scope** (bounded — the rows the catalog predicts, plus their groups), then the full suite only where the bounded run is inconclusive; record detected/missed, the detecting row(s), failure signatures and runtime; revert the diff; verify the worktree is clean. Infrastructure failures (the environment breaks) are recorded and the mutant is re-measured, never counted as missed.

### Step 4 — Analysis → `analysis.md`

Detection rates **per defect class and per test class** (normative, defect-reproduction, characterization, concurrency where applicable); the false-confidence analysis — rows that detected nothing across the whole experiment are vacuous-pass suspects handed to Part 8's improvement rules; the methodology findings (which hunting passes produced the detecting rows; which produced nothing). Rates are always stated with the sample size; no extrapolation beyond it.

### Step 5 — Contamination control → verified in every artifact

Confirm: no controlled-mutation artifact appears outside this part's directory; no real defect ledger was modified; the report is labeled research in its title and summary.

### Step 6 — Cleanup and report → `cleanup-record.md`, `controlled-bug-discovery-report.md`

Revert every mutation; verify the disposable worktree is clean against its base commit; discard the worktree (its removal is covered by the part's approval); record the disposal. The report: setup, catalog, detection ledger, per-class rates with sample sizes, survivor/vacuous-pass suspects, methodology conclusions, limitations (small sample; mutants designed by the same analysis they evaluate — an inherent circularity, stated plainly; single application), and the explicit separation statement.

## Stop condition

The part is complete when the detection ledger covers the catalog, the worktree is verified clean and discarded, the report exists with its limitations and separation statement, and the workflow state records completion. The findings feed the final report's methodology section (Part 11) — never its application-defect sections.
