# Automated Test Generation Guide — Part 6

How to run the automated test-generation phase (`prompts/06-test-generation.md`) on a PHP/Laravel application, review its output, and decide what comes next. Written for the human directing the work; the prompt itself is written for the agent. Everything here is application-independent: substitute your target repository and follow the same steps.

## What this phase is — and the distinctions that govern it

The agent takes the Part 5 prioritized test backlog and turns it into **real test code in the target's own test framework**: it first discovers the target's actual testing conventions (wiring, isolation semantics, fixture and assertion idioms — verified against the installed vendor tree, not assumed), defines binding generation rules, oracle/outcome semantics, test organization, static quality gates and a risk-based batch plan, then generates the tests batch by batch, re-verifying every planned assumption against source before writing code. Concurrency rows get a dedicated battery design: independent worker processes against a shared disposable database, with a fail-closed safety gate. A final **independent review** re-reads every generated declaration against source, hunts for tests that could pass vacuously, and delivers the execution-blocker register and the handoff plan. The phase runs under **Scenario A discipline**: source only, nothing executed, no application or configuration modification, no custom framework.

It is **not** a runtime phase: every generated test is a statically reviewed artifact with runtime status `not-run`. The phase's product is verified-by-review test code plus the semantics the execution phase must follow when interpreting outcomes.

Eight distinctions govern everything you review:

1. **Source-only generation is not runtime-assisted generation.** No test run, bootstrap or database contact informs the generated code at generation time. Anything dynamic (outcomes, discovery counts, worker behavior, timings) is handed to the execution phase as a recording obligation, not observed here.
2. **Baseline-informed is not blind.** A generation with access to prior baseline execution reports and the installed vendor tree (read-only) is *baseline-informed source-only analysis* — more accurate on fixtures, prerequisites and response shapes, still never a runtime source. A generation without them is *blind* and must say so, because its predictions are correspondingly weaker. The validated pilot was baseline-informed; its accuracy depended on it. The reports must state which situation applies to your target.
3. **A generated test is not an executable verified test.** Statically reviewed means the code satisfies the gates by inspection against source; it has never run and may fail to even load. Only execution confers "executed" — and even a green run means conformance to the assertion, never correctness.
4. **Syntax validity is not runtime correctness.** A clean lint proves the file parses, nothing more. "Lint clean" is a gate, never a verdict; any report phrasing it as evidence a test works has blurred the phase's core distinction.
5. **Scenario coverage is not code coverage.** This phase covers behavioral questions from the backlog — one per test. No coverage driver runs; coverage vocabulary is forbidden; "untested" claims are inventory claims.
6. **Test declarations are not expanded dataset cases.** One dataset-parameterized declaration is N independently executable cases with independently adjudicable outcomes. Counts are kept separate everywhere and reconciled to the CSVs of record.
7. **A passing defect-reproduction test is not health.** Green normative = conformance. Green defect-reproduction = a predicted defect reproduced (the opposite of health). Green characterization = as-built behavior documented, correctness never implied. A batch is never "green" on raw pass counts — and never because defect-reproduction rows pass.
8. **No race reproduction is not proof of race absence.** An all-green race run over N valid synchronized attempts is recorded as "no reproduction in N valid attempts" and the candidate stays open. One valid reproduction confirms. A below-target run is inconclusive, never a non-reproduction claim.

One boundary rule governs the code itself: **test-specific helper code is not custom testing infrastructure.** In-test fault doubles, uniquely named file-scoped helpers, framework-provided fakes/clock/limiter controls, groups, datasets, skip guards — and, for concurrency only, test-owned process glue (plain process spawning, a worker entry point, support files placed where test discovery provably cannot load them) — are within the existing framework's capabilities and are expected. A runner, an orchestration package, a new dependency, a modified shared test configuration, a custom base class, or anything the application imports is a custom framework and is forbidden. The deliverable must run under the target's own plain test command with zero new setup.

## Prerequisites

| Requirement | Notes |
|---|---|
| Target repository | The PHP/Laravel application at a known commit — ideally the same commit the prior phases analyzed. The tree is only written with the generated tests and this phase's reports. |
| Part 5 backlog | **Required.** The prioritized test backlog (with its scenario inventory, bug candidates, product-decision register and testability assessment) is the input contract. Without it, run Part 5 first — this phase does not invent scenarios. |
| Prior-phase reports | Baseline and environment reports make the generation baseline-informed (fixtures, prerequisites, response shapes, suite behavior). Discovery and static-analysis reports help. Absence is recorded and downgrades prediction confidence honestly. |
| A coding agent | Any agent capable of reading files and running read-only commands plus mechanical syntax lint (`php -l`). The prompt is agent-independent. |
| Read access to the installed vendor tree | The agent verifies framework semantics (refresh-trait behavior, discovery rules, throttle keys, the testing request cycle) against the locked vendor source. If no installed vendor tree exists in the source worktree, a read-only copy at the target's locked versions is the honest substitute — never a different version. |
| No execution environment | Nothing is run. A disposable no-network container with read-only mounts is the approved pattern for linting when the host lacks a compatible PHP runtime. |
| Human review time | The final review's corrections and the execution-blocker register are the input to your execution-phase decisions; plan to read them. |
| Output location | Default: `testing/06-test-generation/` inside the target repository. |

## Invoking the prompt

1. **Fill in the inputs** (or accept the defaults):

   | Input | Example |
   |---|---|
   | `TARGET_REPOSITORY` | `/home/user/projects/my-app` (default: agent's working directory) |
   | `OUTPUT_DIRECTORY` | `/home/user/projects/my-app/testing/06-test-generation` (default) |
   | `FUNCTIONAL_ANALYSIS_REPORTS` | `/home/user/projects/my-app/testing/05-functional-analysis` (default) |
   | `DISCOVERY_REPORTS` / `STATIC_ANALYSIS_REPORTS` / `ENVIRONMENT_REPORTS` / `BASELINE_REPORTS` | the defaults, if those phases ran |
   | `GENERATION_SCOPE` | e.g. "strategy + first batch only", or full (default) |
   | `RUNTIME_CONSTRAINTS` | e.g. "read-only analysis; lint via the disposable no-network container" |

2. **Give the prompt to the agent** as a single message containing the full text of `prompts/06-test-generation.md` plus your input values — or reference the file by path if the agent can read this repository.
3. **Do not tell the agent what result you expect.** No expected test counts, batch counts, defect counts or "the suite should end up mostly green." An agent biased toward your expectation will generate tests that confirm it.
4. **Do not shortcut the discipline.** In particular: no "just run one test to check it loads" (that is the execution phase's job and breaks the evidence boundary), no editing the target's `phpunit.xml` to make placement easier, no softening an assertion the agent reports as too hard to satisfy — a row that cannot be generated honestly is deferred with a reason, not forced.
5. **Expect several sessions' work.** The strategy alone is a session; each batch is its own gated unit; concurrency and the final review add more. The prompt's parts are deliberately sequenced — strategy before code, batch before batch, review before handoff.

## Expected outputs

A strategy directory, one directory per generated batch, a concurrency directory (only if the backlog has concurrency rows), and a final-review directory:

| File | Answers |
|---|---|
| `existing-test-conventions.md` | What are the target's actual test framework wiring, isolation semantics, fixture and assertion idioms — verified where? |
| `generation-rules.md` | What binding rules does every generated test follow? |
| `oracle-and-outcome-semantics.md` | What does each test class assert, and what will a pass or a fail mean when the tests finally run — including the adjudication protocol and the aggregate-reporting rule? |
| `test-organization.md` | Where do generated tests live, how do they run separately and together, and how do the classes stay identifiable — with zero shared-configuration changes? |
| `generation-batches.md` + `generation-plan.csv` | Which scenarios went to which batch, in what order, why — and which are deferred, why? (The CSV is the per-scenario index of record.) |
| `database-and-fault-injection-strategy.md` + `concurrency-strategy.md` | How will persistence, integrity, rollback, fault injection and (if applicable) races be verified honestly? |
| `quality-gates.md` | Which static gates must every file pass before handoff? |
| Strategy `summary.md` | Are the metrics reconciled, the risks named, the first batch justified, the evidence base stated? |
| Per batch: test files + manifest + traceability + quality review + implementation decisions + deferred list + lint log | Was every planned assumption re-verified, every file gate-reviewed and lint-clean, every count reconciled? |
| Concurrency set: architecture + scenario map + safety preflight + execution readiness | Is the battery genuinely multi-process, fail-closed, synchronized, budgeted and honestly labeled? |
| `final-generation-summary.md`, `independent-quality-review.md`, `findings-and-corrections.csv` | What did the independent re-read of every declaration find and correct — and was anything weakened? (Correct answer: never.) |
| `unified-test-manifest.csv`, `unified-scenario-traceability.csv` | Do all batches reconcile into one machine-verified inventory? |
| `test-isolation-review.md`, `concurrency-safety-review.md` | Can the generated tree coexist with the existing suite without contamination? Is the battery safe by construction? |
| `execution-blockers.md`, `scenario-b-handoff.md` | What is statically unresolved by design, which execution stages does each item block, and what is the binding execution sequence? |

## Reviewing the outputs

Do not accept the generation unreviewed. Work through this checklist:

1. **Check the evidence-base statement first.** The strategy summary must say whether the generation is baseline-informed or blind, and what that implies. A report that hides which situation applies is overclaiming provenance.
2. **Verify the convention discovery is real, not recited.** Spot-check the load-bearing vendor-verified claims: the refresh/isolation semantics (per-test transaction rollback vs re-migration — a wrong claim here poisons every isolation decision), the discovery/wiring rules that decide where generated files may live, the throttle-key or limiter semantics if any test touches them. Any framework fact asserted without a vendor-tree citation is suspect.
3. **Run the plan reconciliation yourself.** CSV-aware parse of the generation plan against the Part 5 backlog: unique ids, bidirectional id match, batch sums equal the backlog, priority and class sums equal. Then check each batch summary's counts against its own manifest — and confirm **declarations and dataset-expanded cases are counted separately** everywhere.
4. **Audit the predetermined assertions.** Read a sample of generated tests across classes: normative rows must assert the oracle (never the predicted defect, never a bare failure status); defect-reproduction rows must assert the predicted defective behavior with their marker and the expected-correct behavior only in comments; characterization rows must carry pending-decision markers. Any "either outcome" satisfaction — including subtle ones like a rollback test that passes when nothing was ever written — is a defect in the generation, not a plan.
5. **Hunt the vacuous passes yourself.** The independent review's most valuable search is "could this test pass without exercising the intended behavior?" Spot-check the highest-risk rows: rollback tests (is pre-fault state captured inside the double before the throw?), integrity tests (are row *contents* snapshotted, or only counts?), relationship assertions (could they hold tautologically?), boundary datasets (does each case independently exercise its boundary?). The review must show evidence this search happened.
6. **Check the re-verification trail.** Every batch's implementation decisions must show plan assumptions re-verified against source — with at least some reconciliations where plans changed (mechanisms replaced, oracles corrected, rows split or reclassified, dependencies dropped). A batch that inherited every plan assumption untouched has not done Step 10.1; one that silently simplified a mechanism it could not implement has broken a harder rule.
7. **Verify nothing was weakened.** Corrections from the final review must only strengthen oracles, documentation or attribution. Compare the findings CSV against the code: any "correction" that relaxes an assertion, drops a negative control, or reclassifies a pending product decision as settled is a scope violation.
8. **Check the isolation review per mechanism.** Helper names unique across the whole suite (existing file-scoped helpers are global PHP functions — one collision fatals the run); no duplicate test identities; clock/locale/mock/listener restoration in hooks, with listener-cleanup choices verified against the application's own registered hooks; the battery provably outside default discovery and outside the suite's global refresh wiring (vendor-cited, not assumed).
9. **Check the concurrency honesty** (if applicable): fail-closed gate as the first statement of every test — resolving the *effective* connection (including URL/socket/read-write overrides), an explicit opt-in absent by default, and skipping before any write; workers re-validating the gate; the external preflight documented as commands to run, never executed, never probing by attempting the destructive operation, never printing credentials; interval overlap asserted per attempt; the attempt ledger separating valid/reproduced/invalid/timeout; below-target runs failing as inconclusive; the positive control defined and sequenced first; and the preflight's network-scope and privilege items listed as **unproven blockers**, not silently assumed safe.
10. **Verify the guardrails on the write scope.** `git status` shows exactly the generated test tree and the output directory. No application source, no existing test, no `phpunit.xml`, no test wiring, no base class, no dependency manifest touched. No new dependency anywhere. The only new code outside test files is the concurrency battery's test-owned support/worker files — placed where discovery provably cannot load them.
11. **Scan for foreign values.** No scenarios, candidates, expected results, paths, versions, counts, database names, container names or credentials copied from another environment's reports — including this workflow's pilot reports. Every batch structure and every number must derive from this target's own backlog.
12. **Read the execution-blocker register before planning execution.** It is the contract for the next phase: each hard blocker names the execution stage it blocks and its resolution requirement; each runtime verification requirement names what raw evidence the execution phase must record. Treat anything it lists as unresolved as exactly that.

If you find issues, ask the agent to correct the specific reports and files — keeping the format conventions, correcting content while keeping scenario and candidate identifiers stable. Exceptions that need correction everywhere they appear: runtime claims stated as results, either-outcome assertions, merged declaration/case counts, "green health" derived from defect-reproduction passes, weakened oracles, and any custom-infrastructure code.

## Common execution failures and solutions

All of the following were observed in validation of this workflow; the reusable solutions are verified, not theoretical.

| Symptom | Cause | Solution |
|---|---|---|
| A planned mock seam silently cannot intercept the call (container binding vs static call, facade resolution path) | The mechanism was assumed from generic framework knowledge | Verify every seam against the locked vendor tree before writing the double: which listener actually fires, which resolution path the production call takes; replace the mechanism and record the reconciliation |
| A rollback test passes even when nothing was written | The fault double captured only a boolean sentinel — "rolled back" and "never executed" were observationally identical | Require pre-fault evidence: the double captures the actual database state immediately before throwing, and the post-act assertions prove both execution and restore |
| An integrity test claims rows are unchanged but only counted | Count equality is compatible with arbitrary content changes | Require id-ordered raw-row snapshot comparison before/after, plus identity checks |
| A planned in-test configuration flip turns out inert (routes/config evaluated at boot) | The plan assumed runtime-configurable behavior that is actually boot-fixed | Re-verify the evaluation point; where a genuine second application boot is required, use the framework's own primitives, restore process-global state explicitly in a `finally`, and prove the gate's effect with a differential control; record what remains repointed |
| A scheduled-task test plan assumes the schedule is reachable from a plain HTTP test | Console boot and HTTP boot register different things | Verify the registration path in the vendor tree; invoke the target's own registered event/seam, or the documented command fallback; never duplicate the cleanup logic |
| A sequential fallback variant would quietly masquerade as coverage of a race | The plan allowed a labeled fallback | Decline the fallback when it duplicates an existing sequential row at equal depth — reconcile the plan row to the real engine; a labeled sequential variant documents ordering only and claims nothing about interleaving |
| The concurrency battery's fixtures are invisible to workers | The suite's global refresh wiring wraps the orchestrating test in a transaction; committed fixtures are the requirement | Detect the conflict in the strategy; resolve by relocating the battery outside the wired directory scope with per-file base-class binding (vendor-verified directory-prefix rule) — never by editing shared wiring or manually committing the wrapping transaction |
| Support/worker files get discovered as tests, or the battery leaks into default runs | Placement assumed rather than proven | Verify the discovery suffix and boot-loading rules in the vendor tree; place support files where discovery provably cannot load them; prove the default suite's discovery set is unchanged |
| A gate/preflight claims network isolation that was never established | A user-defined bridge network is not internal; "no published ports" is not full isolation | The preflight records the network's actual internal flag as a **blocking decision** for the execution phase; no network claim may be made from the name alone |
| `migrate:fresh` privileges assumed because plain migrations worked | The environment proved less than the battery needs | List the required privilege set as an execution-phase blocker with a recorded `SHOW GRANTS` requirement — never probe by attempting the destructive operation |
| A generated test's runtime prerequisite (built frontend assets, an image extension) is only discovered at execution time | The prerequisite is an environment fact, not a source fact | Record render/extension prerequisites per row in the plan from the baseline/environment reports, and again in the execution-blocker register with their rebuild recipes |
| Cross-report counts disagree; batch summaries merge declarations with dataset cases | Naive comma-splitting; count vocabulary drift | CSV-aware parse everywhere; the CSVs are the counts of record; keep scenarios / declarations / expanded cases separate in every table |
| The final review accepts the batch reviews' verdicts | The reviewer reused the author's conclusions | Enforce the independent stance: every declaration re-read against source with the fixed checklist; findings and corrections ledgered with severity and evidence; the vacuous-pass search mandatory |

## Completion criteria

The phase is complete when:

- [ ] The strategy exists and reconciles: every backlog scenario assigned to exactly one batch or explicitly deferred with a reason and revisit path; sums verified by CSV-aware parse; conventions vendor-verified; the oracle/outcome semantics, adjudication protocol and aggregate-reporting rule defined; the isolation conflict (if any) flagged and routed
- [ ] Every scheduled batch is generated: predetermined assertions, per-test class groups, markers and unique helpers throughout; re-verification reconciliations recorded; every file gate-reviewed with `file:line` evidence and lint-clean with preserved raw output; manifests and traceability reconcile with the plan and backlog; predicted outcomes recorded as predictions only
- [ ] The concurrency battery (if applicable) is generated with its isolation conflict resolved as a documented vendor-verified deviation; fail-closed gate, external preflight, synchronization, attempt ledger, timeout handling, positive control and outcome vocabulary all defined; support files provably outside discovery
- [ ] The independent final review re-read every declaration against source; the vacuous-pass search is evidenced; every finding corrected or documented; nothing weakened; the inventory recalculated and reconciled across every CSV; cross-suite isolation reviewed per mechanism
- [ ] The execution-blocker register and Scenario B handoff plan exist, with the binding execution sequence and adjudication vocabulary restated; the methodological limitation statement (baseline-informed vs blind, source-only, nothing executed) is explicit
- [ ] `git status` shows exactly the generated test tree and the output directory; no application source, existing test, shared test configuration or dependency manifest was modified; no dependency installed; no test executed; no custom testing framework introduced — every mechanism is the target's own framework capability or test-owned glue
- [ ] No values from other environments (including this workflow's pilot reports) appear anywhere in the outputs

## Common mistakes

1. **Reading "generated" as "working".** The deliverable has never run. Planning execution around "the new tests" without reading the blocker register treats a statically reviewed artifact as a verified one.
2. **Accepting lint as verification.** A clean `php -l` over every file is the cheapest gate and the most overread one. It proves parseability and nothing else; the reports must never phrase it as more.
3. **Summarizing a batch by its pass predictions.** "If every prediction holds, N of M pass" is the *wrong* headline: a batch containing a predicted-failing normative row and passing defect-reproduction rows is a batch of findings, not a green suite. The class-separate verdict lines exist precisely so health can never be claimed from raw counts.
4. **Trusting the plan over the source.** Every validated batch found plan assumptions that did not survive re-verification — inert config flips, unreachable seams, missed protections, nonexistent assertion keys. The re-verification trail is the phase's quality signal, not overhead.
5. **Letting an oracle be weakened to finish a row.** The correct outcomes for a row that cannot be generated honestly are: reconcile the mechanism, split the row, or defer with a reason. "Simplify the assertion until it fits" is the one forbidden move.
6. **Merging counts.** Scenarios, declarations and dataset-expanded cases are three numbers; batch tables that report one are wrong, and reconciliations built on them inherit the error.
7. **Treating a sequential or single-process "race test" as race coverage.** Parallel clients against a single-worker server, or in-process parallelism, exercise no interleaving at all. Only independent processes with separate connections against a shared disposable engine — synchronized, repeated, ledgered — count, and their all-green outcome still never refutes.
8. **Assuming the disposable database name proves safety.** A name is a safety property at best; isolation is proven by the environment phase's separate evidence (configuration isolation and network isolation are separate properties). The gate checks the full effective connection; the preflight checks what PHP cannot see.
9. **Missing the helper hazard.** File-scoped test helpers are global PHP functions; one name collision with an existing helper fatals the entire suite. Uniqueness across the whole suite is a gate, not a style preference.
10. **Skipping the human gate.** The phase deliberately ends before execution. Running the generated tests "to see how they do" without the blocker register's sequence (baseline green first, discovery counts verified, per-class execution, adjudication protocol) forfeits the interpretability of every result — including the ones you were most eager for.

## After this phase

- Review the outputs against the checklist above, then read `execution-blockers.md` and `scenario-b-handoff.md` end to end: they define what the execution phase must resolve and record before any generated result means anything.
- The **bug-candidate inventory** and the **product-decision register** from Part 5 remain the triage backbone: predicted-fail normative rows and defect-reproduction rows are the execution phase's confirmation instruments; characterization rows stay executable while decisions pend.
- Execution belongs to the **Scenario B phase** (a later part of this workflow) in the isolated environment prepared by Phase 3, under the baseline-first discipline of Phase 4: original baseline green before interpretation, discovery counts verified, per-class execution with raw logs, every failure adjudicated under the protocol before any candidate is promoted or refuted, the concurrency preflight and isolation decisions recorded, the positive control green before any race row's result is interpreted.
- Any defect the review surfaced in the *generated tests themselves* is corrected in this phase's artifacts, with a findings-ledger entry; any defect it surfaced in the *application* is recorded, never fixed here.
- The generation stays valid until the target's source, tests, dependencies or prior-phase reports change materially. Re-run the phase (fresh reports, fresh commit identity) rather than patching old tests by hand; a changed application is a new generation, not an erratum.
- Do not start the execution phase from this guide — the next phase has its own prompt and guide (see the repository README for implementation status).
