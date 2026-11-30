# Baseline Prompt — Phase 4: Baseline Suite Execution (Scenario B)

> Reusable, application-independent prompt for executing a target application's existing test suite, as committed, inside the isolated local environment prepared in Phase 3 — preserving every run's evidence, classifying every failure, remediating only environment-level blockers, and reporting an honest baseline that is never assumed green.
> Hand this entire file to any coding agent, together with the inputs below (or rely on the defaults).
> Expected duration: one to two working sessions on a repository of typical Laravel size, provided the Phase 3 environment is verified ready.
> The phase ends **after the baseline is recorded and reconciled**: no new tests are written, no discovered defect is fixed, and no coverage or mutation run happens.

## Inputs

| Input | Meaning | Default if not provided |
|---|---|---|
| `TARGET_REPOSITORY` | Path to the PHP/Laravel application | The agent's current working directory |
| `OUTPUT_DIRECTORY` | Path where the phase reports are written | `TARGET_REPOSITORY/testing/04-baseline/` (create it if missing) |
| `DISCOVERY_REPORTS` | Path to this target's Phase 1 discovery reports (the static test inventory) | `TARGET_REPOSITORY/testing/01-discovery/`. If absent, derive the static inventory directly from the repository and record that discovery input was missing. |
| `ENVIRONMENT_REPORTS` | Path to this target's Phase 3 environment reports (run wrapper, verified isolation, database refresh semantics, optional second engine) | `TARGET_REPOSITORY/testing/03-local-environment/`. **If absent, or the Phase 3 summary does not state the environment ready, STOP and report the blocker.** This phase executes tests; it never improvises an environment to run them in. |
| `RUNTIME_CONSTRAINTS` | Commands the agent may execute on the host | Container-based execution with the target bind-mounted at a workspace path, using the Phase 3 run wrapper — see Execution rules |

## Objective

You are a coding agent performing **Phase 4 (baseline suite execution)** of a testing workflow on a PHP/Laravel application. You will execute the application's **existing** test suite — as committed, unmodified — inside the already-prepared isolated environment, and turn what actually happens into a preserved, classified, reconciled baseline record.

The phase produces:

- a **preflight-verified reuse** of the existing Phase 3 environment — nothing rebuilt, reinstalled or "improved" speculatively before the first run;
- the **initial baseline run** on the untouched environment, preserved verbatim;
- a **classification of every unsuccessful test** into environment / test-configuration / test-defect / application-defect / unknown, made before anything is fixed;
- **evidence-based environment remediation only**: each sanctioned fix is one recorded change with the target's own evidence justifying it, followed by one separate retry run with fresh logs;
- a **stability-verified final baseline** in whatever color it actually is — green, red and mixed are all valid outcomes;
- a **reconciled inventory**: executed tests vs the static discovery inventory, per module;
- when a disposable second engine exists, a **separate second-engine baseline** with its own runs, counts and stability evidence — or a verified readiness state and exact procedure, if executing it is explicitly out of scope;
- a **reusable recipe** capturing the generic procedure and this target's hard-won specifics.

This prompt does not assume any specific application, framework or test-framework version, database engine, host toolchain, container runtime, frontend build tool, test count, or result. Derive every fact from the target repository and its earlier-phase reports. Do not copy values from any other environment's reports, including pilot reports of this workflow.

Explicit non-goals, for emphasis: no new tests; no edits to existing tests or application code; no dependency changes; no coverage or mutation measurement; no HTTP server; no production or external-service contact. A green baseline is **not** a claim of application correctness — it means the application matches what its own tests assert today. A red baseline is **not** automatically an application defect — it may be an environment gap. The baseline records what is; it does not grade it.

## Execution rules (non-negotiable)

1. **Write scope.** You may write only: (a) `OUTPUT_DIRECTORY` — reports, raw outputs, and the results ledger; (b) the sanctioned runtime artifacts that remediation requires inside the repository — gitignored build outputs (e.g., installed frontend dependencies, built assets) and, where justified by evidence, a rebuild of the committed test-tooling image definition from Phase 3's configuration subdirectory; (c) nothing else. Host state outside the repository is never modified.
2. **No suite or application modification.** `tests/`, `app/`, `config/`, `routes/`, `database/`, `composer.json`/`composer.lock`, `phpunit.xml`/test config, and frontend dependency manifests are never edited. No test is added, removed, skipped, filtered out, or weakened. `git diff` on tracked files must be empty at the end except for documented test-tooling changes; `git status` may show only sanctioned new artifacts.
3. **Existing environment reuse before rebuild.** Do not rebuild, reinstall, reconfigure or "upgrade" any working component of the Phase 3 environment before the first run — preflight verifies, it does not renovate. Restoring a Phase 3 component to the state its reports record (e.g., starting a stopped container) is restoration, not a change; record it. Every other change must wait for a classified failure that justifies it.
4. **Sequential, complete execution.** The suite runs the way its own default runner and configuration invoke it: no parallelism flags, no subset filters, no random-order shuffling, no stop-on-first-failure. Every run executes every discovered test.
5. **Default test configuration preserved.** Every run uses the target's own test configuration (`phpunit.xml`/`.env.testing`) unmodified, with the default test database it defines. A second-engine run, when in scope, is a separate invocation driven by per-run environment overrides only — never a configuration edit.
6. **Isolation inherited and re-proven.** Every run uses the Phase 3 run wrapper (user, mount strategy, network per workload class). Runs that provably need no network use the engine's no-network mode (e.g., `--network none`); state which network each run class used and why. Re-verify the resolved test configuration — the effective test database and drivers — under exactly the harness's own environment variables, rather than trusting outside-harness defaults or Phase 3 statements alone.
7. **Every run is fully preserved.** Each run captures: human-readable stdout and stderr, the exit code, wall-clock duration, and a machine-readable per-test result file (the runner's JUnit XML or equivalent) — each to its own separately named files, decided **before** the command runs. A retry never redirects to a previous attempt's paths. Run 1 is never overwritten, edited, or re-run under a different identity.
8. **One change, one retry, one ledger entry.** After classifying the initial run, remediate one environment blocker at a time: record the change (what, which files, the evidence that the *environment* — not the application — is wrong), then execute a fresh full run with fresh log paths, and compare it per-test against the previous run. No batched changes; no fix without a classified failure pointing at it; no unrecorded changes.
9. **Evidence-based remediation only.** Only environment-level blockers are fixed (missing build artifacts, missing extensions, unreachable or misprovisioned services). Every fix cites target-repository evidence — the CI pipeline's own steps, the lock file's requirements **and suggestions**, the committed image definitions. A suspected application defect or test defect is **recorded as a finding for later phases**, never fixed here.
10. **Stability is repeated, never assumed.** The final baseline run is repeated at least once, identically — same command, same environment, same worktree, immediately consecutive — and compared per-test from the machine-readable results. Any outcome flip is investigated and recorded. The stability verdict states the number of runs actually observed (n) and claims nothing beyond them.
11. **The inventory is reconciled.** Executed tests are reconciled per module against the Phase 1 static inventory and the Phase 3 discovered count; discrepancies are findings, not rounding errors.
12. **Separate engines get separate baselines.** A second-engine baseline (when in scope) is a separate invocation with its own raw output sets, its own counts, and its own stability pair. Default-engine and second-engine results are never merged or averaged into one number.
13. **Credentials never leak.** Phase 3's credential rules carry over unchanged: random, disposable, stored only in the gitignored env files, passed via env-file mechanisms, never echoed into logs or reports, never copied from another environment.
14. **Evidence and certainty labels.** Every factual claim about the target cites `relative/path:line`. Every non-obvious claim is **Confirmed** (directly verified), *inferred* (reasoned, not fully verified), or *unknown* (with the reason).
15. **No automation scripts.** Commands are executed ad hoc and recorded verbatim with their exit codes; this phase produces documents only — no orchestration tooling, no custom framework.
16. **No coverage, no mutation.** The baseline measures pass/fail reality only. Coverage vocabulary is forbidden: saying which passing tests *exercise* a behavior is an inventory statement, never a coverage claim, and a report that implies measured coverage without a coverage driver is defective.

## Mandatory distinctions

Apply these in every report where they are relevant:

1. **A green baseline is not application correctness.** GREEN means: the application, today, matches what its own existing tests assert, under the resolved test configuration and engine. It does not validate the asserted behavior, close feature gaps, or measure coverage. A red or mixed baseline is an equally valid outcome — the baseline is a record, not a grade, and the phase completes honestly in any color.

2. **Environment failure vs test-configuration failure vs test defect vs application defect.** The same red run can mean four different things, and only the first is fixable in this phase. Classify before fixing. Evidence that a failure is environmental: the target's own CI performs a step the local environment skipped; the lock documents (require *or* suggest) something the environment lacks; the target's own images ship something the test-tooling image lacks. A failure with no such evidence is a finding, not a to-do.

3. **Static expectations are hypotheses; execution is the proof.** A conclusion from an earlier phase — "tests don't reference built assets, so assets aren't needed" — is a hypothesis until a run confirms it. A runtime contradiction of a static conclusion is a *finding about the earlier phase*, recorded honestly and fed back to the reusable documentation, never hidden. Only execution can disprove an environment assumption; no amount of grepping can prove one.

4. **CI parity is the environment standard — and it extends beyond `composer install`.** What the target's own CI performs before and during its test job defines what a faithful environment contains: frontend dependency installation and asset builds, PHP extension provisioning (CI images or explicit extension-install steps), and any environment variables the job sets. Gaps between the CI pipeline and the local environment are the first place to look when tests fail. Two frequent blind spots:
   - **Frontend build requirements.** An asset build the CI performs is part of the suite's contract even when no test references built assets — view rendering itself can depend on the asset pipeline (a layout template invoking the framework's asset-manifest helper), which no grep of the test files can detect.
   - **Optional PHP extensions.** An extension the lock merely *suggests* is invisible to platform-requirement checks, yet framework test helpers can hard-require it — test file factories that generate binary fixtures (images, archives) are the canonical case. The lock's `suggest` entries and the target's own CI and production images document what the environment should ship.

5. **Reproducibility scope is what was observed.** Stability claims state n (the runs executed). "Stable across n=2 observed runs" is honest with its caveat recorded; it is not a statistical flakiness claim, and it must not be phrased as one.

6. **Duration variance is not flakiness.** Sub-second jitter in per-test or per-module durations across identical runs is scheduler noise. Only outcome flips (pass↔fail↔error), assertion-count changes, or new/deleted tests between runs are flakiness signals.

7. **Executed inventory is not coverage.** Reconciliation reports which discovered tests ran, passed, and what functional behavior they exercise — never which lines, paths or branches were executed. No coverage driver is enabled in this phase by design; the reports must not borrow its vocabulary.

## Procedure

Work through the steps in order. Each step names its output report. Gaps are findings: report the absence with evidence and continue with what is feasible.

### Step 1 — Baseline preflight (read-only) → `environment.md`

Verify and record, each item with evidence. **No remediation happens here** — gaps you find are recorded as anticipated remediation paths, not fixed.

1. **Git identity and integrity** — branch, commit, clean/dirty tree. Diff the application, tests, dependency manifests and test configuration against the commit the earlier phases analyzed. Any difference is a finding: the baseline would measure a different tree than was analyzed.
2. **Phase 3 artifact verification** — the runtime image exists (record its identifier and how it was produced: registry digest or locally built from the committed definition); `vendor/` present; the test configuration unmodified since Phase 3; re-run the platform-requirements check.
3. **Discovered test count** — the runner's list-only mode (no execution); reconcile against the Phase 1 static inventory and the Phase 3 discovered count.
4. **CI configuration inspection** — read the target's own CI pipeline definitions and enumerate every step performed before and during the test job: frontend dependency install and asset build, PHP version and extension provisioning, environment variables, database setup. This is the **environment-parity checklist** the baseline inherits: any step CI performs that the local environment skipped is a candidate root cause for failures and a candidate remediation. Also inspect what the target's production or deployment images install beyond the lock's requirements.
5. **Optional-extension scan** — the lock's `suggest` entries (or equivalent), especially any documented as required for specific helpers the existing tests use (e.g., binary-file-generating test factories); diff against the runtime's loaded extensions. Gaps are recorded with their evidence as anticipated remediations — not fixed pre-run (Execution rule 3).
6. **Resolved test-configuration probe** — bootstrap configuration resolution under **exactly the harness's environment variables** (the set the test configuration declares) and record the effective test database, drivers, and feature switches. A probe outside those variables shows a different (non-test) configuration; record that distinction.
7. **Isolation re-verification** — which network each run class will use and why; port listings for any running container (empty unless the engine publishes them); credential storage status (present, gitignored, never echoed). State which isolation properties are structural (no-network mode) vs inferred from driver state.
8. **Prior-phase hypotheses** — record the expectations earlier phases left (e.g., a frontend-asset decision) as *hypotheses to be confirmed or contradicted by the initial run*, with their original evidence and the remediation path if the run contradicts them.

### Step 2 — The initial baseline run (untouched environment) → `raw/run1-*`, `commands.md`, `baseline-results.csv`

1. Decide the output paths **before** executing: stdout, stderr, exit code, wall time, and the machine-readable result file, all under `raw/` with distinct names for this run.
2. Execute the full suite **sequentially** (Execution rule 4), under the preserved default test configuration and default database, in the Phase 3 run wrapper, with the network isolation appropriate to the run class, with machine-readable results enabled, and wall-clock timed from outside the runner.
3. Record the exit code, the result counts (passed / failed / errors / skipped / risky), assertions, framework-reported and wall-clock durations.
4. Start the **results ledger** (`baseline-results.csv`) and append every subsequent run to it: run label, what (if any) change preceded it, counts, assertions, exit code, durations.
5. **Do not change anything before this run is fully saved.** The initial run is the evidence of what the environment as-prepared actually produces; its failures are the raw material for classification.

### Step 3 — Failure classification → `failure-analysis.md`

1. From the initial run's machine-readable results, enumerate **every** unsuccessful test — failures and errors listed separately — each with its reported symptom (exception, message, failed assertion).
2. Root-cause and classify each into: **environment/dependency problem**, **test-configuration problem**, **existing test defect**, **potential application defect**, or **unknown** (with the reason). A downstream failure — a test failing only because another root cause broke its precondition — is linked to that root cause, not given an independent one.
3. Every environment classification cites target-repository evidence: the CI step the environment skipped, the lock requirement or suggestion the runtime lacks, the image content gap. A classification without evidence is *unknown*, not a guess.
4. Categories with zero members are stated explicitly (e.g., "zero failures classified as application defects") — silence is not a claim of zero.
5. **Nothing is fixed yet.** Classification precedes remediation; remediation choices come from this table.

### Step 4 — Evidence-based environment remediation → change ledger in `failure-analysis.md`, one retry run per change

1. Remediate environment-class blockers **one at a time**. For each change, record: what was changed, which files were touched, the evidence that the environment — not the application or its tests — was wrong, and then execute a **fresh full run** with fresh log paths, comparing per-test against the previous run.
2. Typical sanctioned changes (each still requires its own evidence):
   - **Build the locked frontend assets** — install from the committed lock only (no manifest changes), at the tool version the target's own CI pins (fall back to the lock's allowed range if parity is unattainable — recorded). Outputs are gitignored build artifacts; record where they land and where the application expects them.
   - **Add a missing PHP extension to the test-tooling image** — only when the target's own evidence names it (a lock `suggest` entry documented as required by a testing helper; a CI or production image that ships it). Modify the committed test-tooling definition from Phase 3's configuration subdirectory (a test-environment artifact, not application code), rebuild, self-verify the extension is loaded and functional before re-running the suite.
   - **Restore a misprovisioned service** to its Phase 3 verified state.
3. After each change: a full-suite run (never a filtered subset), a per-test comparison against the previous run, and a ledger row stating which failures the change resolved and which remained.
4. Non-environment findings (application defects, test defects, configuration problems) are recorded for later phases — with their evidence — and never fixed here.
5. Iterate until the CI-parity checklist from Step 1 is satisfied and no failure remains whose root cause is environmental — **or until the remaining failures are genuinely non-environmental, which is a valid terminal state**: a red baseline with complete classification completes the phase honestly.

### Step 5 — Stability verification → `stability-report.md`

1. Repeat the final run **identically**: same command, same environment, same worktree state, immediately consecutive — only time differs.
2. Compare the two runs from their machine-readable results: total counts, assertions, exit code, per-test outcomes (every test's identity and status), stderr emptiness, durations.
3. Record the verdict with n and its caveats: which runs were compared, what varied (durations are expected to jitter — Mandatory distinction 6), and the scope limit that the claim covers only the observed runs.
4. Include per-module durations if the machine-readable results provide them, with duration variance explicitly attributed to noise unless outcomes flipped.

### Step 6 — Test inventory reconciliation → `test-inventory-reconciliation.md`

1. Reconcile **per module** (per test file or equivalent grouping): the Phase 1 static count vs the count actually executed. Explain every delta; look specifically for orphan tests (executed but never statically inventoried), shadowed tests (inventoried but not executed), duplicates, and data-provider expansion surprises.
2. State what the passing tests **functionally verify**, grouped by module — as a behavioral inventory only, explicitly labeled as not measured coverage (Mandatory distinction 7).
3. State what remains **unverified**: the feature gaps carried forward from Phase 1 (the baseline run adds no coverage by design), plus anything the runs revealed (e.g., behavior that only looks tested because a helper short-circuits it).
4. Record **how** behavior is verified: the database refresh strategy's verified semantics (from Phase 3, re-cited), which external ports are faked versus real, and the depth class of the assertions (page-component/props-level vs rendered-output-level, content spot-checks vs full-content assertions).

### Step 7 — Second-engine baseline (conditional) → separate `raw/` sets, sections in the reports

1. **No second engine was provisioned in Phase 3:** record not-applicable, with the reason, and stop this step.
2. **A second engine exists and is in scope:** verify readiness read-only first (container up, no published ports, network membership, disposable schema and unprivileged user present — re-checking, not trusting, Phase 3's evidence). Then execute the suite as a **separate invocation** driven by per-run environment overrides only (the default test configuration stays untouched — the override mechanism was verified in Phase 3). Requirements: a full sequential run, its own machine-readable results and raw set, its own stability pair, and its own entries in the results ledger. Expect different timings than the default engine (per-test transaction round-trips plus a one-time full migration); time a full run before judging. Never run it in the same invocation as the default-engine baseline; never merge its counts with anything.
3. **A second engine exists but executing it is explicitly out of scope** (operator decision): verify readiness read-only, document the exact procedure for the phase that will run it (invocation, override mechanism, expectations), and record the non-execution as a deliberate scope decision — never as an implied passing result.
4. Isolation honesty carries over: state which network the second-engine run used and what that network does and does not isolate. If the engine's network is an ordinary bridge, outbound access is possible — say so; if outbound isolation is required, recreate the network with the engine's internal option first and re-verify.

### Step 8 — Reusable recipe → `reusable-baseline.md`

1. The **generic procedure** (preflight → initial run → classify → remediate-with-retries → stability → reconcile → second engine), written so a future phase or another agent can reproduce the methodology.
2. The **exact commands as executed on this target** — target-specific values are legitimate here because this document belongs to the target's own reports; values from *other* environments are never copied in.
3. The **hard-won specifics**: anything this target taught that would be expensive to relearn (asset requirements, extension gaps, wrapper quirks, network facts).
4. The second-engine procedure (executed or prepared), with its isolation scope stated precisely.
5. **What this baseline is not**: not code coverage, not engine-universal validation, not an endorsement of the asserted behavior.

### Step 9 — Summary → `summary.md`

1. **The verdict, explicitly**: green, red, or mixed, with exact counts, assertions, exit code, and durations — traced to raw outputs.
2. **Scope limits stated in the same breath**: reproducibility claimed only for the runs observed (n stated); a passing suite is not verified application correctness; nothing here is coverage.
3. **The execution ledger**: every run (what preceded it, result, exit, durations) and every change (evidence, files touched, its retry).
4. **Key findings**: what the failures were, what they taught about the environment, what non-environmental findings were recorded for later phases.
5. **Constraint compliance**: the explicit list of what was not done (no test edits, no dependency changes, no coverage, no production contact, credentials untouched).
6. **Changes made this phase**, each with its evidence.
7. **Deliverables table**: every file and its content.

## Expected deliverables

Write exactly these to `OUTPUT_DIRECTORY`:

| File | Content |
|---|---|
| `environment.md` | Preflight verification: git identity and integrity, Phase 3 artifact verification, the CI-derived environment-parity checklist, the optional-extension scan, the resolved test-configuration probe under the harness's env vars, isolation re-verification, prior-phase hypotheses recorded as expectations |
| `commands.md` | Every command executed with its exit code; the chronological execution ledger (run → change → run) |
| `baseline-results.csv` | Machine-readable per-run results: run label, preceding change (if any), pass/fail/error/skip counts, assertions, exit code, framework-reported and wall-clock durations |
| `failure-analysis.md` | The classification table of every unsuccessful test (symptom → root cause → class, with target-repo evidence), zero-count categories stated, the change ledger (each environment fix with its evidence and its retry run), constraint compliance |
| `stability-report.md` | The repeat-run comparison (counts, assertions, exit, per-test outcomes, durations), per-module durations if available, the flakiness verdict scoped to the runs observed (n stated) |
| `test-inventory-reconciliation.md` | Per-module static ↔ runtime reconciliation with deltas and orphan/shadow analysis, what passing tests functionally verify (inventory only), what remains unverified, how behavior is verified |
| `reusable-baseline.md` | The generic baseline procedure, the exact commands as executed on this target, the hard-won specifics, the second-engine procedure, and what this baseline is not |
| `summary.md` | The verdict with scope limits, execution ledger, key findings, constraint compliance, changes made, deliverables table |
| `raw/` | One complete, separately named output set per attempt — initial run, each remediation retry, stability repeats, second-engine runs, plus preflight and change logs. Never edited after the fact; a retry never writes to a prior attempt's paths |

## Report format conventions

- Title each report with the target application's name, as declared in the repository.
- Start each report with a line stating the conventions, e.g.: *All paths relative to the repository root. Evidence given as `file:line`. Confirmed facts unless explicitly marked **inferred** or **unknown**.*
- Prefer Markdown tables for structured facts; every count in prose must trace to a raw output file.
- Every isolation claim states which kind it is (configuration or network) and links its evidence; network claims are accurate about what the chosen network mode does and does not block.
- Every stability claim states n; every remediation states the failure it answers and the evidence that justified it.
- No coverage vocabulary without a coverage driver (there is none in this phase).
- No credential value appears anywhere; no pilot- or other-environment-specific version, database name, username, path, or test count is copied into any report.

## Completion criteria and stop condition

The phase is complete when:

1. All reports exist in `OUTPUT_DIRECTORY` with their required sections populated (or explicitly marked not-applicable with a reason), plus `raw/` containing one complete, separately named output set for every run executed — no attempt overwritten, no run missing its machine-readable results.
2. Preflight verified the existing environment **read-only**: git integrity against the analyzed commit, Phase 3 artifacts functional, platform requirements passing, the discovered test count reconciled, the CI-derived parity checklist recorded, and the resolved test database and drivers probed under the harness's own environment variables.
3. The initial run was executed on the untouched environment — sequentially, under the preserved default test configuration, with the isolation appropriate to the run class — and preserved verbatim before any change was made.
4. Every unsuccessful test from the initial run is classified with its symptom, root cause, and (for environment classes) target-repository evidence; zero-member categories are stated explicitly.
5. Every remediation is one change-ledger entry (what, files touched, evidence that the environment — not the application — was wrong) followed by one fresh full run with fresh log paths; no fix lacks a preceding classified failure; no batched or unrecorded changes.
6. The final baseline is stated with exact counts, assertions, exit code and durations, and was repeated at least once identically with a per-test comparison from the machine-readable results; the stability verdict states n and claims nothing beyond it.
7. The executed inventory is reconciled per module against the Phase 1 static inventory and the Phase 3 discovered count, with discrepancies explained — and the reconciliation contains no coverage vocabulary.
8. Any second-engine baseline was executed and reported separately from the default-engine baseline (own raw sets, own counts, own stability pair), or its verified readiness and exact procedure were documented with the non-execution recorded as a deliberate scope decision.
9. The repository is unmodified apart from sanctioned artifacts: `git diff` empty on tracked files except documented test-tooling changes; test, application, dependency-manifest and test-configuration files untouched; no credential value appears anywhere; no coverage or mutation run occurred; no HTTP server started; no production or external-service contact.
10. `summary.md` states the verdict explicitly — green, red, or mixed, with its scope limits: what the baseline is (the existing suite's actual, observed behavior in the prepared environment) and what it is not (verified application correctness, code coverage, or an endorsement of the asserted behavior).

The baseline's **color is not a completion criterion**. A red or mixed baseline with complete, honest evidence completes the phase; a green baseline without preserved runs does not.

Then **STOP**. Do not write or modify tests, do not fix application or test defects discovered during classification, do not enable coverage or mutation tooling, do not start an HTTP server, do not "improve" the suite or the environment beyond the classified blockers — even if invited to continue. Test refinement and coverage/mutation validation are later phases and require human review of this phase's output first.
