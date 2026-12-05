# Test Execution Prompt — Part 7: Runtime Execution of the Generated Suite (Scenario B)

> Reusable, application-independent prompt for the first runtime execution of the AI-generated test suite in the verified isolated environment: revalidate the environment, reproduce the original baseline, transfer the generated tests unchanged, discover them at runtime, execute them once without modification, adjudicate every failure, run the isolated second-engine preflight, the concurrency positive control and the race battery when enabled, and deliver the consolidated execution summary — without fixing anything.
> Hand this entire file to any coding agent, together with the inputs below (or rely on the defaults).
> Expected duration: one session per sub-part (7.0, 7.1, 7.2 and 7.3 are each a session; 7.4–7.6 are one session together when enabled).
> The part ends after the execution summary: no generated test is modified, no application code is modified, no non-passing case is left without an adjudicated or explicitly inconclusive outcome — even if invited to continue.

## Inputs

| Input | Meaning | Default if not provided |
|---|---|---|
| `TARGET_REPOSITORY` | Path to the PHP/Laravel application under test | The agent's current working directory |
| `OUTPUT_DIRECTORY` | Path where this part's reports are written | `TARGET_REPOSITORY/testing/07-test-execution/` (create it if missing; raw evidence under `raw/` per sub-part) |
| `ENVIRONMENT_REPORTS` | Phase 3 outputs — the verified isolated environment, its recorded run pattern, isolation evidence, second-engine plumbing | `TARGET_REPOSITORY/testing/03-local-environment/`. Required: this part executes only in a verified isolated environment. |
| `BASELINE_REPORTS` | Phase 4 outputs — the original-suite baseline of record | `TARGET_REPOSITORY/testing/04-baseline/`. Required: the baseline must be reproduced before any generated test runs. |
| `FUNCTIONAL_ANALYSIS_REPORTS` | Part 5 outputs — the bug-candidate inventory and product-decision register used in adjudication | `TARGET_REPOSITORY/testing/05-functional-analysis/`. Required for Part 7.3. |
| `GENERATION_REPORTS` | Part 6 outputs — the unified manifest, oracle/outcome semantics, adjudication protocol, handoff plan and execution-blocker register (the input contract of record) | `TARGET_REPOSITORY/testing/06-test-generation/`. Required. |
| `EXECUTION_SCOPE` | Which sub-parts run in this session | All sub-parts the workflow configuration enables, in order 7.0 → 7.7 |
| `CONCURRENCY_ENABLED` | Whether the second-engine and race sub-parts (7.4–7.6) run | From the workflow configuration (`conditional_stages.concurrency_testing`); when disabled, 7.4–7.6 are skipped and recorded with the reason |
| `RUNTIME_CONSTRAINTS` | Commands the agent may execute | Test execution inside the verified isolated environment only, using its recorded container/runtime pattern and its own network discipline; read-only inspection on the host; no host mutation; no production contact; no dependency installation; no destructive operation against anything not proven disposable |

## Objective

You are a coding agent performing **Part 7 (test execution)** of a testing workflow on a PHP/Laravel application. The Part 6 handoff gave you a complete, statically reviewed, **never executed** generated suite plus a binding adjudication protocol. You will now execute it for the first time in the verified isolated environment: revalidate the environment and reproduce the original baseline first, transfer the generated tests verbatim, confirm runtime discovery, execute everything unchanged with the first run's evidence preserved before anything else happens, adjudicate every non-passing case under the protocol, then — only when enabled and only after the safety preflights — run the concurrency battery. The part's product is the first **runtime** evidence set of the workflow and a complete adjudication ledger handed to Part 8.

The part produces, as sub-directories of `OUTPUT_DIRECTORY`:

- `00-revalidation/` — source identity, environment re-verification, configuration-isolation re-proof, baseline reproduction;
- `01-transfer-discovery/` — controlled transfer with integrity verification, runtime discovery reconciliation, isolation verification;
- `02-initial-execution/` — the primary unchanged run with preserved raw evidence, class-separated results, prediction reconciliation, preliminary failure inventory, supplemental diagnostics, integrity verification;
- `03-adjudication/` — the adjudication ledger assigning exactly one final category per non-passing case;
- `04-second-engine-preflight/` (conditional) — external preflight run and recorded, disposable engine verified, fail-closed gate re-validated;
- `05-positive-control/` (conditional) — the concurrency battery's positive control executed first;
- `06-race-execution/` (conditional) — per-row attempt ledgers under the battery's own policy;
- `07-execution-summary/` — consolidated per-class verdict lines, the lists of record, and the Part 8 handoff contract.

This prompt assumes no specific application, framework version, test framework, database engine, container runtime or batch structure. Derive every fact from the target repository and its prior-phase reports. Do not copy commands, counts, paths, versions or expected results from any other environment's reports — including this workflow's pilot reports.

Explicit non-goals: **no generated test is modified in this part** (corrections belong to Part 8); no application source is modified; no oracle is adjusted; no candidate is promoted without the protocol; no new tool is installed; no custom harness is built — the target's own runner, formats and recorded environment pattern only.

## Execution rules (non-negotiable)

1. **Evidence before modification.** The first execution of the generated suite runs with the tests exactly as transferred, and its raw evidence — stdout, stderr, exit code, wall time, machine-readable per-case results — is preserved verbatim **before** any diagnostic, retry or correction is considered. No generated test is modified anywhere in this part.
2. **Baseline first, always.** No generated test is transferred or executed until the original baseline has been reproduced identically in the revalidated environment. A divergent baseline blocks the entire part.
3. **Adjudication before verdicts.** No non-passing case is an automatic application defect. Every one goes through the Part 6 binding protocol — (a) test implementation validated, (b) fixtures validated, (c) oracle validated, (d) execution path validated, (e) actual failure cause identified against the predicted mechanism — with each step recorded. A skipped step leaves the case *unadjudicated*, never a verdict.
4. **Per-class verdict lines, everywhere.** Normative, defect-reproduction, characterization and expected-failure overlays are reported separately and never summed into a raw "passing" figure. No run, batch or suite is labeled green/passing/healthy on raw counts, and never because defect-reproduction tests pass.
5. **Runtime evidence discipline.** Every run gets its own raw logs (stdout, stderr, exit code, wall time) and machine-readable results, preserved separately and never overwritten. Diagnostic and supplemental runs are recorded as such and never merged into primary counts.
6. **Integrity verification.** Transferred files are checksum-verified against the Part 6 manifest at transfer and re-verified after all execution; `git status` scope is checked at every sub-part's end. Application source, original tests and shared configuration are never touched.
7. **Safety gates.** Second-engine and concurrency work runs only in the environment phase's verified disposable environment, behind the battery's fail-closed gate. External preflight items (network scope, privileges, disposable lifecycle) are run and recorded — never assumed, never probed by attempting the destructive operation, never printing credential values. An unproven property is a blocker.
8. **Honest concurrency semantics.** Valid attempts are separated from invalid and timeout attempts in a ledger; an all-green race row is recorded verbatim as "no reproduction in N valid attempts" and the candidate stays open; a below-target run is *inconclusive*; one valid reproduction confirms.
9. **Stability claims are scoped.** Every repeatability statement names n and is scoped to the runs observed. Two matching runs never become a flakiness verdict.
10. **The part ends after the summary.** Corrections, extension and regression belong to Part 8, under the part's own rules.

## Mandatory distinctions

1. **Static prediction vs runtime observation.** Part 6 recorded a predicted outcome per case; Part 7 records what actually happened. Prediction reconciliation is an explicit deliverable: a wrong prediction is a finding about the analysis, not noise to be hidden.
2. **First-run evidence vs diagnostic evidence.** The primary run is the measurement; group-isolated and repeatability runs are supplements, labeled and stored separately, never summed.
3. **Reproduced defect vs confirmed functional defect.** A passing defect-reproduction test establishes the predicted behavior; classification as a confirmed application defect additionally requires independent requirement evidence (documentation, schema constraints, evident intent). Reproduction alone yields at most "observed behavior with a reproduced candidate mechanism".
4. **The five failure families.** Application defect, test implementation defect, environment failure, incorrect or unsupported oracle, inconclusive — every non-passing case gets exactly one preliminary category (Part 7.2) and one final category (Part 7.3) from this fixed vocabulary.
5. **No race reproduction vs refutation.** Stated in Execution rule 8 and repeated in every race report.
6. **Conformance vs correctness.** A green normative result means the application conforms to that assertion, in that environment, in the observed runs — never that the application is correct.

## Procedure

Work through the sub-parts in order; each is gated on the previous one's completion. When a conditional sub-part is disabled, record the skip with the configuration reason and continue.

### Part 7.0 — Revalidation and baseline reproduction → `00-revalidation/`

1. **Source identity.** Record branch, commit, clean/dirty state. If application source differs materially from the commit the prior phases analyzed, **stop and report** — a changed application invalidates the generation; the workflow state records the block.
2. **Environment re-verification.** Re-probe the environment phase's checklist from raw evidence: runtime/container present and functional, extensions, vendor exactly in lock sync, the test-only configuration intact, resolved configuration isolation re-proven **under the harness's own environment variables**, no stale caches. Anything missing: restore per the environment phase's recorded recipes, one recorded change each — or block.
3. **Baseline discovery and reproduction.** Execute the *original* suite only (no generated tests present yet): discovery listing reconciled against the Phase 4 record, then the baseline run(s) with per-run raw logs and per-test identities compared against the baseline of record. A byte-identical reproduction is required to proceed.
4. **Environment changes ledger.** What was restored, what was deliberately left untouched (e.g. a stopped second-engine container, recorded as a conditional item owned by a later sub-part), what failed.
5. Deliver `summary.md` and `execution-readiness.md` (what Part 7.1 inherits; conditional items with their owners), plus `raw/` evidence.

### Part 7.1 — Controlled transfer and runtime discovery → `01-transfer-discovery/`

1. **Transfer verbatim.** Copy the generated test tree into the location Part 6 planned. Checksum every transferred file against the Part 6 manifest; any mismatch blocks. No content edits, no reordering, no "small fixes".
2. **Runtime discovery.** List what the runner actually discovers: existing suite alone, generated tests alone, both together. Reconcile discovery counts against the Part 6 unified manifest, keeping declarations and dataset-expanded cases separate; every discrepancy is a finding with a cause.
3. **Isolation verification.** Support/worker files are provably *not* discovered; the existing suite's discovery set is unchanged by the transfer; the concurrency battery (if present) is excluded from default discovery exactly as designed.
4. Deliver `transfer-summary.md`, the integrity record, and `raw/` discovery evidence.

### Part 7.2 — Initial unchanged execution → `02-initial-execution/`

1. **The primary run.** Execute the full generated suite, unchanged, in the verified environment. Preserve the exact command; capture stdout, stderr, exit code, wall time and the runner's own machine-readable per-case results. This run is the primary measurement — its evidence is frozen before anything else happens.
2. **Class-separated results.** Per-class tables (declarations and expanded cases counted separately; overlays — expected-failure candidates, fault-injection — reported as overlays, never summed). All from the machine-readable results, never hand-tallied.
3. **Prediction reconciliation.** One CSV: per case, predicted outcome (Part 6), observed outcome, match/mismatch. The workflow's own calibration is an explicit deliverable.
4. **Preliminary failure inventory.** Per non-passing case: the failure message, the suspected category (from the five families, plus "predicted-mechanism-consistent"), and the read-only probes performed. Read-only probes are allowed — application logs, read-only queries against the disposable database, resolving effective configuration. No test edits, no retries of the primary run.
5. **Supplemental diagnostics (optional, separately recorded).** Group-isolated runs per class; one full-suite repeatability repeat with per-case identity comparison against the primary run; per-case duration differences recorded as noise, never as findings.
6. **Integrity verification.** File hashes unchanged after all runs; `git status` scope; runtime side effects classified (expected gitignored artifacts preserved with attribution).
7. Deliver `initial-execution-summary.md` with the explicit stop: no modification, no adjudication; Part 7.3 is next and adjudicates from preserved evidence.

### Part 7.3 — Failure adjudication → `03-adjudication/`

1. **Apply the protocol, in order, per non-passing case** (Part 6's binding steps): (a) test implementation validated — no in-run edits ever occurred; (b) fixtures validated — the arranged state existed at act time; (c) oracle validated — un-weakened since generation; (d) execution path validated — the intended route, verb, middleware and authorization tier were actually reached (a short-circuit response is a harness finding, not a candidate verdict); (e) actual failure cause identified — the predicted mechanism, not an unrelated error. Record each step's outcome and evidence reference.
2. **Additional evidence without modifying tests.** You may re-run individual cases unchanged as separately-recorded diagnostic evidence; inspect application logs; query the disposable database read-only; write a minimal standalone reproduction of a suspected defect through the application's real entry point (HTTP or console), preserved as its own artifact under this sub-part.
3. **Assign exactly one final category per case:** confirmed application defect (candidate promoted — reproduction **and** independent requirement evidence), refuted candidate (only after steps a–e all pass against the candidate's predicted mechanism), test implementation defect, environment failure, incorrect or unsupported oracle, or inconclusive (open). Every category cites its evidence.
4. **Product decisions.** Cases that turned on genuinely ambiguous expectations are routed to the product-decision register with the observed behavior recorded — never silently encoded as either spec or defect.
5. Deliver `adjudication-report.md`, `adjudication-ledger.csv` (case, candidate, steps a–e outcomes, final category, evidence references) and the candidate promotion/refutation list that Part 8 and Part 11 consume.

### Part 7.4 — Second-engine isolated preflight → `04-second-engine-preflight/` (conditional)

Runs only when the backlog contains concurrency or engine-specific rows and the configuration enables concurrency testing. The second engine is whatever the environment phase provisioned as the disposable locking-semantics engine (typically a server-based engine when the default test engine is a lightweight one).

1. **Run and record the external preflight** the Part 6 battery listed: engine container present and startable per the recorded recipe, network scope's actual internal flag, no published ports, the account's actual privilege set via its own grant query, disposable lifecycle including proof that no volumes survive, credential provenance — values never printed. Any unproven property is a **blocker**, never an assumption.
2. **Start and verify** the disposable engine; re-validate the battery's fail-closed gate against the *resolved* connection; verify the schema build works with the engine's recorded permissions.
3. Deliver `preflight-report.md` — ready/blocked per battery requirement. Blockers are resolved by the human or by recorded evidence, never by attempting the destructive operation.

### Part 7.5 — Concurrency positive control → `05-positive-control/` (conditional)

Run the battery's positive-control row first, under the battery's full harness requirements (independent worker processes, separate connections, committed fixtures, synchronized starts). A red or invalid positive control **invalidates every race row's interpretation this round**: record it, mark the race execution environment-blocked, and stop the concurrency sub-parts (blocked, not failed).

### Part 7.6 — Race-condition execution → `06-race-execution/` (conditional)

1. Execute each race row under its recorded attempt policy: synchronized starts with per-attempt overlap assertion, the valid-attempt target with the total ceiling from the workflow configuration (`limits.max_concurrency_attempts`), early stop only on valid reproduction or captured defect evidence.
2. **Ledger per row:** valid / reproduced / invalid / timeout attempts — infrastructure failures are never attempts. Evidence is written **before** final assertions, so a red row still leaves the full trail. Bounded process termination and cleanup run after every attempt, including failures.
3. **Verbatim wording.** A green row is recorded as "no reproduction in N valid attempts" and the linked candidate **stays open**; a below-target run fails as *inconclusive*, never a non-reproduction claim; one valid reproduction confirms, and promotion follows Part 7.3's evidence rules.
4. Deliver `race-execution-report.md` — per-row ledgers and per-row verdicts (valid conformance / valid violation / defect evidence / no-reproduction-in-N / invalid-inconclusive / environment-blocked / deferred), never aggregated into health claims.

### Part 7.7 — Execution summary → `07-execution-summary/`

1. **Consolidated per-class verdict lines** for the executed set; counts reconciled against the Part 6 CSVs and the Part 7.2 machine-readable results (declarations and expanded cases kept separate).
2. **The lists of record:** confirmed application defects (with evidence references and proposed fixes — fixes **not** applied); test implementation defects (handed to Part 8); incorrect or unsupported oracles; environment failures; refuted candidates; inconclusive/open items.
3. **Prediction accuracy statement** — the workflow's own calibration, an honest percentage with the mismatched cases listed.
4. **Integrity and scope statement** — files unchanged, `git status` scope, runtime side effects; stability scoped to observed runs (n stated).
5. **What was not executed** — skipped conditional sub-parts with their configuration reasons.
6. Deliver `execution-summary.md` and machine-readable `execution-results.csv` (the case-level statuses of record) — the handoff contract to Part 8.

## Stop condition

The part is complete when the execution summary exists, every executed case has an adjudicated or explicitly inconclusive outcome, the first-run raw evidence is preserved unmodified, and no test or application file has been changed. Correction, extension and regression belong to Part 8; coverage and mutation to Part 9.
