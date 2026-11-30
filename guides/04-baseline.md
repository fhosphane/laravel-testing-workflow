# Baseline Guide — Phase 4

How to run the baseline suite execution phase (`prompts/04-baseline.md`) on a PHP/Laravel application, review its output, and decide what comes next. Written for the human directing the work; the prompt itself is written for the agent. Everything here is application-independent: substitute your target repository and follow the same steps.

## What this phase is — and the distinctions that govern it

The agent executes the application's **existing test suite, as committed**, inside the isolated environment prepared in Phase 3, and stops before anything is improved: the environment is verified read-only and reused (never rebuilt speculatively), the initial run is preserved verbatim on the untouched environment, every unsuccessful test is classified before anything is fixed, only environment-level blockers are remediated (one recorded change and one retry run each, justified by the target's own evidence), the final baseline is repeated identically for a stability verdict, the executed inventory is reconciled against the static discovery inventory, and any second-engine baseline is executed and reported separately.

Five distinctions govern everything you review:

1. **The baseline is a record, not a grade.** A green suite proves only that the application matches what its own tests assert today — never that the asserted behavior is correct, never that the features without tests are covered, never that measured code coverage exists (no coverage driver runs in this phase). A red or mixed baseline is an equally valid outcome; the phase completes honestly in any color.
2. **Classify before fixing — and only the environment class is fixable here.** The same red run can mean an environment gap, a test-configuration problem, a defective test, or a genuine application defect. Only the first gets remediated in this phase, and only with target-repository evidence (the CI step the environment skipped, the lock requirement or *suggestion* the runtime lacks, the image content gap). Everything else is recorded as a finding for later phases — never fixed in place.
3. **Static expectations are hypotheses; execution is the proof.** An earlier phase's conclusion ("tests don't reference built assets, so assets aren't needed") is a hypothesis until a run confirms it. A runtime contradiction is a finding about the earlier phase, recorded honestly and fed back into the reusable documentation — its appearance in the reports is a sign the process worked, not that it failed.
4. **CI parity is the environment standard — beyond `composer install`.** The target's own CI pipeline defines what a faithful environment contains, including steps no lock file records: frontend dependency installs and asset builds before the test job, PHP extension provisioning, and the job's environment variables. Two blind spots recur: asset builds that view rendering depends on even though no assertion mentions bundles, and extensions the lock merely *suggests* that framework test helpers hard-require (invisible to platform-requirement checks).
5. **Stability claims state n; executed inventory is not coverage.** "Stable across the two observed runs" is an honest, scoped claim — not a statistical flakiness verdict. Reconciliation says which discovered tests ran and what they functionally exercise; it never borrows coverage vocabulary, because no coverage driver ran.

## Prerequisites

| Requirement | Notes |
|---|---|
| Target repository | The PHP/Laravel application at a known commit — ideally the same commit the earlier phases analyzed. The tree is written only with sanctioned artifacts (the phase's reports, gitignored build outputs, documented test-tooling changes). |
| **Phase 3 environment, verified ready** | **Check this yourself before starting.** The Phase 3 `summary.md` must state readiness explicitly, with its run wrapper and isolation evidence. If Phase 3 is missing or incomplete, resolve that first — the baseline prompt refuses to improvise an environment, and that refusal is correct. |
| A coding agent | Any agent capable of reading files and running shell and container commands. The prompt is agent-independent. |
| Discovery reports | This target's Phase 1 output (static test inventory) — the reconciliation step consumes it. If absent, the prompt degrades gracefully and derives the inventory statically. |
| A container runtime | The same engine Phase 3 proved functional for the invoking user (or the lock-compatible host toolchain Phase 3 validated). Nothing new is installed on the host for this phase. |
| Network access | Only where a remediation requires it (e.g., installing locked frontend dependencies). The suite runs themselves stay on the isolation networks Phase 3 established. |
| Output location | Default: `testing/04-baseline/` inside the target repository. |
| Scope decision on the second engine | Decide up front whether a second-engine baseline (if Phase 3 provisioned one) is in scope for this phase or deferred. Either is acceptable; the prompt requires it to be explicit. |

## Invoking the prompt

1. **Fill in the inputs** (or accept the defaults):

   | Input | Example |
   |---|---|
   | `TARGET_REPOSITORY` | `/home/user/projects/my-app` (default: agent's working directory) |
   | `OUTPUT_DIRECTORY` | `/home/user/projects/my-app/testing/04-baseline` (default) |
   | `DISCOVERY_REPORTS` | `/home/user/projects/my-app/testing/01-discovery` (default) |
   | `ENVIRONMENT_REPORTS` | `/home/user/projects/my-app/testing/03-local-environment` (default) |
   | `RUNTIME_CONSTRAINTS` | e.g., "the second-engine baseline is out of scope for this phase" |

2. **Give the prompt to the agent** as a single message containing the full text of `prompts/04-baseline.md` plus your input values — or reference the file by path if the agent can read this repository.
3. **Do not tell the agent what result you expect.** No expected pass counts, no expected duration, no "the suite should be green." An agent biased toward green will find ways to report green; the baseline's value is its honesty.
4. **State scope exclusions explicitly** (second engine in or out; any tighter runtime constraints), because silence becomes the agent's default.
5. **Watch the boundaries.** During the phase the agent must not: modify any test or application file, run a filtered or partial suite, run coverage or mutation tooling, start an HTTP server, fix a classified application or test defect, batch multiple environment fixes between runs, overwrite a prior run's logs, or merge second-engine results with the default-engine baseline. If it proposes any of these, remind it of the execution rules — or stop it.
6. **Expect one to two sessions' work.** Every run either completes with preserved evidence or produces a documented finding; there are no silent skips.

## Expected outputs

Eight reports plus raw evidence, in `OUTPUT_DIRECTORY`:

| File | Answers |
|---|---|
| `environment.md` | Was the existing environment verified and reused (not rebuilt)? What does the target's own CI do before its test job — the parity checklist the baseline inherits? What extensions does the lock *suggest* and the runtime load? What database and drivers does the harness actually resolve, probed under the harness's own env vars? Which earlier-phase hypotheses are on record? |
| `commands.md` | Exactly what was executed, in what order, with exit codes — the chronological ledger of runs and the changes between them |
| `baseline-results.csv` | One row per run: what change preceded it, counts, assertions, exit code, durations |
| `failure-analysis.md` | Why did the initial run fail (if it did)? Every unsuccessful test classified with evidence; which zero-count categories are explicit; what environment changes were made, each with the failure it answers and the retry that verified it |
| `stability-report.md` | Does the final baseline reproduce? The repeat-run comparison, per-test and per-module, with the number of runs observed stated and duration jitter attributed to noise |
| `test-inventory-reconciliation.md` | Do executed tests match the static inventory per module — no orphans, no shadowed tests? What do passing tests functionally verify (as inventory, explicitly not coverage)? What remains unverified? |
| `reusable-baseline.md` | How to reproduce this baseline on this target: the generic procedure, the exact commands, the hard-won specifics, the second-engine procedure, and what the baseline is not |
| `summary.md` | The verdict — green, red, or mixed — with its scope limits, the execution ledger, key findings, and constraint compliance |
| `raw/` | One complete, separately named output set per attempt: stdout, stderr, exit code, wall time, machine-readable results — failures and retries preserved side by side, never overwritten |

## Reviewing the outputs

Do not declare the baseline established unreviewed. Work through this checklist:

1. **Run the claims-vs-raw audit.** Pick every verdict-relevant number (counts, assertions, exit codes, the stability comparison) and check it against the preserved raw output. Any count that does not trace to a run's raw file or machine-readable results is disqualifying.
2. **Verify the initial run is intact and untouched-environment.** `raw/run1-*` (or the target's naming) must exist complete — stdout, stderr, exit code, machine-readable results — and must show the environment *as Phase 3 left it*, before any remediation. The execution ledger must show no change preceding it.
3. **Check the classification precedes the fixes.** `failure-analysis.md` must classify every unsuccessful test before any change ledger entry; each environment classification must cite target-repository evidence (CI step, lock requirement or suggestion, image content). "Zero application defects" must be stated, not implied by omission — and a zero you doubt is a zero to spot-check against the raw failure output.
4. **Check the change ledger discipline.** One change → one retry run → one comparison, each with fresh log paths. A fix without a classified failure pointing at it, two changes between runs, or a retry writing over a previous attempt's logs are all violations.
5. **Check for scope creep.** Run `git diff` and `git status` yourself: no test, application, dependency-manifest, or test-configuration file modified; the only tracked-file change (if any) is the documented test-tooling definition; the only worktree additions are the phase's reports, gitignored build outputs, and the raw evidence.
6. **Verify the stability comparison is per-test, not per-summary.** The two final runs must be compared from their machine-readable results (identical test identities and statuses), with n stated, duration variance attributed to noise, and no claim extending beyond the runs observed. If any outcome flipped, the report must investigate it rather than average it away.
7. **Check the reconciliation arithmetic and vocabulary.** Per-module static vs runtime counts must add up and match the machine-readable results; orphans, shadowed tests and provider expansions must be addressed; and the report must not use coverage vocabulary anywhere (no coverage driver ran — "exercised by a passing test" is the strongest permitted claim).
8. **Check the second-engine handling against your scope decision.** If executed: separate invocation (per-run env overrides only — default config untouched), separate raw sets and counts, its own stability pair, and honest network language about its isolation. If deferred: verified readiness, the exact future procedure, and the non-execution recorded as a deliberate decision — never an implied pass.
9. **Verify the resolved test configuration was probed under harness conditions.** The effective test database and drivers must come from a probe run under exactly the harness's environment variables — not from outside-harness defaults, not from Phase 3 statements alone.
10. **Confirm the CI-parity checklist exists and was used.** `environment.md` must enumerate what the target's own CI does before its test job (frontend builds, extension provisioning, env vars), and every remediation should be traceable to that checklist or to lock/image evidence. A remediation with no evidence is an assumption wearing a fix's clothes.
11. **Scan for secrets.** No credential value in any report or raw log; second-engine runs must use the Phase 3 env-file mechanism, not inline credentials.
12. **Read the verdict's scope limits.** `summary.md` must state, alongside the verdict: the observed-runs scope (n), that green means "the application matches what its own tests assert," and that nothing here is coverage or correctness validation. A verdict without its limits is incomplete no matter what color it is.

If you find issues, ask the agent to correct the specific reports — keeping the same format conventions — rather than re-running the phase. Exceptions that need correction everywhere they appear: coverage vocabulary, unstated n, evidence-free remediations, and any tampering with the initial run's record.

## Common execution failures and solutions

All of the following were observed in validation of this workflow; the reusable solutions are verified, not theoretical.

| Symptom | Cause | Solution |
|---|---|---|
| Feature tests fail en masse with an exception about a missing asset manifest (or every rendered page errors) | The suite's environment expects built frontend assets — the target's own CI builds them before testing, and view rendering needs them even when no assertion references bundles | Build the locked assets from the committed lock at the CI-pinned tool version; outputs are gitignored; record one change + one retry with fresh logs. Never conclude "tests don't need assets" from a grep — only a run can prove it |
| A test errors on a missing PHP function/extension although the dependency platform check passed | The extension is only a `suggest` entry in the lock — optional for the application, hard-required by a framework test helper (e.g., a binary-file-generating test factory) | Confirm from the lock's suggest text and the target's own CI/production images; add the extension to the test-tooling image, rebuild from the committed definition, self-verify, one change + one retry |
| Failures persist after a correct fix | More than one independent environment gap | Iterate the ledger — one change, one retry each — until the CI-parity checklist is satisfied; never batch fixes between runs |
| A test flips between the repeat runs | Real flakiness (timing, shared state) or unnoticed environment drift between runs | Compare per-test from the machine-readable results; investigate the flip; record honestly with the runs observed. If genuinely flaky, it is a finding for later phases — never edit the test here |
| The second-engine run is dramatically slower than the default | Per-test transaction round-trips over the network plus a one-time full migration | Expected; time one full run before judging; keep it a separate baseline with its own counts |
| A configuration probe reports the wrong database or drivers | The probe ran outside the harness's environment variables | Re-probe under exactly the harness's env vars; outside-harness defaults are a different (non-test) configuration |
| A Phase 3 container is found stopped (e.g., the second engine) | Host reboot or manual stop | Restarting a Phase 3 component to its recorded state is restoration, not remediation — allowed pre-run; record it in the preflight |

## Completion criteria

The phase is complete when:

- [ ] All eight reports exist, each with its required sections populated (or explicitly marked not-applicable, with a reason), plus `raw/` with one complete output set per run — nothing overwritten
- [ ] The existing environment was verified read-only and **reused**: no speculative rebuilds before the initial run; the only changes are evidence-backed remediations, one per retry
- [ ] The initial run was executed untouched, sequentially, under the preserved default test configuration, and preserved verbatim
- [ ] Every unsuccessful test is classified with evidence; zero-member categories stated; only environment-class failures remediated, each with its own change entry and retry run
- [ ] The final baseline — whatever its color — is stated with exact counts and repeated at least once identically; the stability verdict states n
- [ ] The executed inventory reconciles per module against the Phase 1 static inventory and Phase 3 discovered count, with discrepancies explained and no coverage vocabulary
- [ ] Any second-engine baseline is separately executed and reported (own runs, own counts, own stability), or its verified readiness and procedure document a deliberate deferral
- [ ] No credential value appears anywhere; no coverage or mutation run occurred; no HTTP server started; no production or external-service contact
- [ ] The repository is unmodified apart from sanctioned artifacts; `git diff` shows only documented test-tooling changes
- [ ] `summary.md` states the verdict explicitly — with its scope limits: observed runs only, not correctness, not coverage

## Common mistakes

1. **Assuming the baseline must be green.** The baseline records what is. Pressure toward green produces weakened suites, hidden failures, or fabricated counts — the worst possible outcomes of this phase.
2. **Reading green as "the application is correct."** A passing suite means the app matches its own tests — nothing about untested features, risky asserted behavior, or coverage.
3. **Fixing an application or test defect during classification.** The phase's discipline is: classify, record, leave it alone. Fixes belong to later phases with human review.
4. **Batching environment fixes between runs.** Every change must trace to a classified failure and be verified by its own retry — otherwise you cannot know which change bought which result.
5. **Rebuilding the environment speculatively before the first run.** The untouched initial run is the evidence of what the prepared environment actually produces; renovating first destroys that record.
6. **Letting a retry overwrite a previous run's logs.** Distinct paths per attempt, decided before execution; the initial run is never re-run or edited.
7. **Running a filtered subset "to save time."** Every run executes every discovered test; partial runs make counts incomparable and hide orphans.
8. **Claiming stability without stating n.** "Stable" must name the runs it covers; two observed runs is honest with the caveat recorded, ten is stronger — either way the claim stops at the evidence.
9. **Confusing inventory reconciliation with coverage.** No coverage driver ran; "a passing test exercises this behavior" is the strongest true claim.
10. **Merging second-engine results with the default baseline.** Separate engines, separate invocations, separate reports — engine differences are exactly what the separation preserves.
11. **Remediating without target-repository evidence.** A fix justified only by "it seemed missing" is a guess; the CI pipeline, the lock's requirements *and suggestions*, and the target's own images are the admissible evidence.
12. **Hardcoding values from another environment** — a test count, version, duration, or expected result copied from a pilot or previous target. Every number comes from this target's own runs.

## After this phase

- Review the reports against the checklist above, then decide: proceed to **dynamic test refinement** (writing and iterating new tests against the verified environment, fed by the recorded findings and the unverified-behavior backlog), to **coverage/mutation validation**, or resolve recorded findings first.
- The recorded non-environmental findings — potential application defects, test defects, unverified features — are the backlog for those later phases; they were deliberately left unfixed here.
- The baseline stays valid until the target's code, tests, dependencies, CI pipeline, test configuration, or the environment change materially. Re-run the phase (fresh evidence, fresh logs) rather than patching old reports by hand; a changed suite is a new baseline, not an erratum.
- Feed any lessons about environment assumptions back into the reusable Phase 3 documentation — a static conclusion contradicted by execution is exactly the correction loop this workflow is designed to make.
- Do not start the next phase from this guide — each subsequent phase has its own prompt and guide (see the repository README for implementation status).
