# Functional Analysis Guide — Part 5

How to run the agentic functional analysis phase (`prompts/05-functional-analysis.md`) on a PHP/Laravel application, review its output, and decide what comes next. Written for the human directing the work; the prompt itself is written for the agent. Everything here is application-independent: substitute your target repository and follow the same steps.

## What this phase is — and the distinctions that govern it

The agent decomposes the application's entire request surface into functional units, traces every execution path end-to-end, registers the business invariants and test oracles (with a product-decision register for the ambiguities), discovers test scenarios systematically, hunts autonomously for bug candidates — each with a plausible trigger, a traced path and an actively searched counter-evidence record — compares the scenarios against the existing suite at **assertion level**, and assesses how every remaining scenario can be verified with the target's own toolchain. It runs under **Scenario A discipline**: source only, no bootstrap, nothing executed, nothing modified, no test generated. The phase's output is a set of documents, topped by a prioritized test backlog for the test-generation phase that follows.

Seven distinctions govern everything you review:

1. **Candidates are never confirmed defects.** No matter how plausible, no runtime-dependent finding is "confirmed" in this phase — it stays a bug *candidate* with a proposed dynamic verification. Only structural facts verified directly in source (a missing guard, a missing constraint, an operation ordering) may be called confirmed, and even then the behavioral consequence stays a prediction. A report that says "confirmed bug" about runtime behavior has broken the phase's core rule.
2. **Missing tests are not application bugs.** A feature without a test is a suite gap; a behavior diverging from its oracle is a defect candidate. The gap analysis and the candidate inventory are separate instruments; a coverage gap is never evidence of a defect, and a candidate count is never a coverage statistic.
3. **Not every finding is a functional defect.** Latent risks (dangerous surfaces with no reachable triggering input), security-hardening opportunities (real abuse vectors whose mitigation is a policy choice) and ambiguous product requirements (defect status undecidable until a product decision lands) are real findings — but they are classified and counted separately, and candidate-inventory counts are never defect counts.
4. **Product decisions are not settled by the analyst.** Where plausible readings of intent disagree — a documented promise contradicted by code, an undocumented behavior with competing intents — the expectation goes to the product-decision register with the question stated. The implementation is never silently treated as the spec; the affected scenarios get characterization-test paths so the next phase need not block.
5. **Every proposed test has exactly one predetermined assertion and one of three classes.** *Normative verification* asserts the expected-correct behavior from an oracle independent of the implementation (fail = defect confirmed). *Defect reproduction* asserts the predicted defective behavior, visibly marked (fail = candidate refuted, retracted with reasoning). *Characterization* asserts as-built behavior where intent is unsettled, marked pending-decision (pass never implies correctness). Wording that makes either outcome pass ("200 **or** 500") is forbidden — it proves nothing.
6. **A green existing test corroborates; it cannot establish correctness.** TEST-class oracles are implementation-corroborated and cannot dismiss a candidate whose expectation rests on independent evidence. Where the implementation is the only source of an expectation, the row is defect reproduction or characterization — never a silent normative test.
7. **Source-only analysis has honest limits.** Concurrency outcomes, engine-specific semantics, external-system behavior and exact failure modes are predictions; the testability assessment is the handoff instrument that states, per row, what dynamic verification must settle — including the requirement that a race test uses *verified* concurrent server execution, and that an all-green race run means "no reproduction in N attempts", never refutation.

## Prerequisites

| Requirement | Notes |
|---|---|
| Target repository | The PHP/Laravel application at a known commit — ideally the same commit the earlier phases analyzed. The tree is only written with this phase's reports. |
| Prior-phase reports | Phase 1 discovery (application/database maps, line-level test inventory) is the most valuable input. Static analysis, environment and baseline reports are optional but sharpen the analysis; absence is recorded, not blocking. |
| A coding agent | Any agent capable of reading files and running read-only commands. The prompt is agent-independent. |
| No environment | Unlike the Scenario B phases, nothing is executed — no container runtime, database or toolchain is needed. |
| Human availability for product decisions | The phase will surface ambiguous expectations. You (or the product owner) decide them later — the phase flags them and keeps the backlog executable as characterization tests meanwhile. |
| Output location | Default: `testing/05-functional-analysis/` inside the target repository. |

## Invoking the prompt

1. **Fill in the inputs** (or accept the defaults):

   | Input | Example |
   |---|---|
   | `TARGET_REPOSITORY` | `/home/user/projects/my-app` (default: agent's working directory) |
   | `OUTPUT_DIRECTORY` | `/home/user/projects/my-app/testing/05-functional-analysis` (default) |
   | `DISCOVERY_REPORTS` | `/home/user/projects/my-app/testing/01-discovery` (default) |
   | `STATIC_ANALYSIS_REPORTS` | `/home/user/projects/my-app/testing/02-static-analysis` (default) |
   | `ENVIRONMENT_REPORTS` | `/home/user/projects/my-app/testing/03-local-environment` (default) |
   | `BASELINE_REPORTS` | `/home/user/projects/my-app/testing/04-baseline` (default) |
   | `RUNTIME_CONSTRAINTS` | e.g., "read-only analysis only; no network access" |

2. **Give the prompt to the agent** as a single message containing the full text of `prompts/05-functional-analysis.md` plus your input values — or reference the file by path if the agent can read this repository.
3. **Do not tell the agent what result you expect.** No expected unit counts, scenario counts, candidate counts or "the app is probably clean." An agent biased toward your expectation will find ways to confirm it; the analysis's value is its honesty.
4. **Do not shortcut the phase's scope.** In particular: no test generation in this phase (even though the backlog invites it), no bootstrapping "just to check" a prediction, no fixing an obvious defect discovered mid-analysis. Findings are recorded, not resolved.
5. **Expect two to three sessions' work.** The functional map alone is a full session on a typical application; the bug-hunting passes and the gap analysis follow.

## Expected outputs

Eight Markdown reports plus three CSV inventories, in `OUTPUT_DIRECTORY`:

| File | Answers |
|---|---|
| `functional-map.md` | What is the entire request surface, traced end-to-end, and what does each functional unit actually do — inputs, guards, writes, ordering, failure paths, with evidence? |
| `business-invariants.md` | What standing expectations does the application's own evidence imply? Which invariants are at risk? Which expectations are genuinely ambiguous (the product-decision register) and why can't source settle them? |
| `test-oracles.md` | What should later tests assert, per functional unit? How confident is each expectation, and independent of the implementation or not? |
| `test-scenarios.csv` | Which behavioral questions deserve tests, in which categories, with what predetermined expected results? |
| `bug-candidates.md` + `bug-candidates.csv` | Which divergences from oracles were found — each with trigger, path, counter-evidence search and classification? Which prior candidates were re-verified, refuted or dropped, and why? |
| `test-gap-analysis.md` | What does the existing suite genuinely assert (not what its test names promise)? Which scenarios are covered, partial, insufficient, missing, or blocked on a product decision? |
| `testability-assessment.md` | How can each backlog row actually be verified with the target's own toolchain — method, tier, engine, test class with outcome-interpretation rules? Which rows are expected to fail today? What does a legitimate race test require? |
| `prioritized-test-backlog.csv` | What should the test-generation phase build, in what order, with full generation-ready detail per row? |
| `analysis-methodology.md` | How was the analysis actually performed — the reusable recipe, the lessons, and what was deliberately not done? |
| `summary.md` | What are the reconciled metrics, the highest-value findings, the product decisions needed, and the honest limits of everything above? |

## Reviewing the outputs

Do not accept the analysis unreviewed. Work through this checklist:

1. **Run the claims-vs-source audit.** Spot-check the load-bearing `file:line` citations — especially around the highest-severity candidates and the "already tested adequately" claims. Any citation that does not resolve against current source disqualifies the claim it supports.
2. **Check the trust-but-verify pass happened.** Carried-over candidates must show re-verification, not inheritance; at least some prior claims should have been spot-checked (and possibly refuted). A report that agrees with every prior finding without re-examination has not done Step 0.
3. **Check the candidate discipline.** Every candidate needs: a plausible triggering input, a traced path, and a recorded counter-evidence search with its result. A guard-only observation with no reachable trigger must be a latent risk or in the "considered and not reported" section — never a counted functional defect candidate. Refuted candidates must be documented with reasoning (so nobody rediscovers them).
4. **Check the classification arithmetic.** Functional defect candidates, latent risks, security-hardening opportunities, ambiguous product requirements and mixed candidates must be counted separately in both the Markdown and the CSV, and the summary must never present a candidate-inventory count as a defect count.
5. **Check the oracle independence.** No candidate may be dismissed by a TEST-class oracle (an existing green test) when its expectation rests on EXP or INF evidence. AMB expectations must resolve to the product-decision register — the implementation's current behavior must never appear as the silent expected value of a normative row.
6. **Verify the gap analysis is assertion-level.** "Already tested adequately" claims must cite inspected assertions, not test names; "insufficient" rows must say what depth is absent; systemic gaps (absent assertion classes) must be evidenced by inspection of the suite, not assumed.
7. **Run the predetermined-assertion audit.** No scenario or backlog row may accept either outcome as passing. Defect-reproduction rows carry defect markers; characterization rows carry pending-decision markers; expected-failure-candidates are labeled. Any "X **or** Y" expected result is a defect in the report, not a plan.
8. **Validate the CSVs yourself with a CSV-aware parse.** Row counts, unique ids, legal category values, cross-reference resolution (scenario ↔ candidate ↔ PD ↔ invariant ↔ functional unit). Naive comma-splitting will miscount quoted fields — use a real parser. Then check the summary's metrics table against the CSVs: the CSVs are the count of record, and every summary number must trace to one.
9. **Check the concurrency honesty.** Any proposed race test must require verified concurrent server execution (independent processes with separate connections against a shared disposable engine, or demonstrated multi-worker serving) — parallel clients against a single-worker development server must be explicitly disqualified. Synchronized starts, repeated interleavings and reproduction counts must be required; an all-green run must be defined as "no reproduction in N attempts", never as refutation.
10. **Check the response-shape honesty.** Failure-path expectations must name the response shape verified for the client type in play (from the target's own tests and framework wiring) — not a status code copied from generic recollection.
11. **Check for scope violations.** `git status` clean apart from `OUTPUT_DIRECTORY`; no tests generated; no application or test file touched; no bootstrap. Any "I ran the suite to check" is a phase violation, however well-intentioned.
12. **Scan for foreign values.** No functionality, bug candidates, paths, versions, counts or expected results copied from another environment's reports — including this workflow's pilot reports. Every number and every finding must be this target's own.
13. **Read the limitations section.** `summary.md` must state what static reasoning could not settle (runtime confirmation, engine assumptions, external systems, oracle-strength unevenness, coverage not measured). An analysis without stated limits is overclaiming.

If you find issues, ask the agent to correct the specific reports — keeping the same format conventions, correcting content while keeping identifiers stable — rather than re-running the phase. Exceptions that need correction everywhere they appear: runtime claims stated as confirmed, "either outcome passes" assertions, candidate counts presented as defect counts, and implementation behavior smuggled in as a normative expectation.

## Common execution failures and solutions

All of the following were observed in validation of this workflow; the reusable solutions are verified, not theoretical.

| Symptom | Cause | Solution |
|---|---|---|
| The analysis inherits a stale prior-phase claim that turns out to be false | Earlier reports are trusted without re-verification | Enforce the trust-but-verify pass: every carried claim is re-verified against current source; refutations are recorded with reasoning and the candidate is retracted |
| Cross-report counts disagree; the summary's totals don't match the CSVs | CSV fields legitimately contain commas, and reconciliation was done by naive comma-splitting | Validate and reconcile with a CSV-aware parse (a real parser, not `awk -F','`); the CSVs are the count of record; fix the affected rows, not just the counts |
| A scenario's expected result reads "status 200 **or** 500" or "clean **or** partial" | The agent avoided committing to a prediction | Forbid either-outcome wording: every row gets exactly one predetermined assertion and a test class whose outcome-interpretation rules make both outcomes meaningful |
| A "race test" is proposed as N parallel HTTP clients against the default development server | The server is single-worker; parallel clients merely queue and no interleaving is exercised | Require verified concurrent execution: independent application processes with separate DB connections against one shared disposable engine, or a demonstrated multi-worker pool; synchronized starts; repeated interleavings with recorded reproduction counts |
| An odd-looking defensive guard is reported as a bug | No reachable triggering input was traced | Trace every path to the guard before reporting; without a trigger it is at most a latent risk (uncounted as a functional defect) — the retraction template for previously reported non-bugs |
| A documented promise contradicted by code is glossed over as "the code is right" | Doc-vs-code conflicts feel like noise | Register the conflict as a product decision with both readings; affected scenarios become flagged characterization rows, executable without waiting for the decision |
| Validation-failure expectations assert the wrong response shape | The status code was assumed from generic framework knowledge instead of derived from the target's own wiring | Derive failure-path response shapes from the framework's actual behavior per client type (plain page vs XHR/API), verified against the target's own existing tests |
| The gap analysis says a feature is "tested" but the cited test only renders a page | Test names were read instead of assertions | Enforce assertion-level comparison: read what each test expects; "feature is tested" claims must cite inspected assertions; record the assertion-depth finding explicitly |
| Priorities look like a convenience ordering (easy tests first) | Prioritization drifted to cost alone | Re-rank by impact × likelihood × oracle confidence × business importance ÷ verification cost, and require the rationale to be stated |

## Completion criteria

The phase is complete when:

- [ ] All eleven deliverables exist with their required content (or explicit not-applicable reasons), and every CSV validates under a CSV-aware parse
- [ ] `git status` is clean apart from the phase's output directory; nothing was bootstrapped, executed, generated or fixed
- [ ] The request surface is fully traced with documented exclusions; every functional unit carries its required attributes with verified `file:line` evidence
- [ ] Every invariant and oracle is classified with its source; every ambiguity is in the product-decision register; no doc-vs-code conflict was silently resolved
- [ ] Every candidate has a trigger, a traced path, a counter-evidence search, a classification and a proposed dynamic verification; guards without triggers are latent risks or documented drops; refutations are recorded
- [ ] The gap analysis is assertion-level and its counts reconcile exactly with the scenario CSV; adequately-covered scenarios are excluded from the backlog
- [ ] Every backlog row has one test class with outcome-interpretation rules, one predetermined assertion, a method, a tier, an engine requirement and a risk-based priority
- [ ] No runtime claim is stated as confirmed anywhere; the summary separates verified structure from behavioral predictions, states the analysis limitations, and its metrics reconcile with the CSVs as counts of record
- [ ] No values from other environments (including this workflow's pilot reports) appear anywhere in the outputs

## Common mistakes

1. **Reading "candidate" as "bug".** The phase's inventory is dominated, on validated runs, by items that are not functional defect candidates. Counts are reported by class for exactly this reason.
2. **Generating tests in this phase.** The backlog is designed to make test generation tempting; the phase's discipline is analysis only. Generation without human review of this output defeats the review gate.
3. **Bootstrapping "just to check" one prediction.** One bootstrap breaks the Scenario A evidence boundary for the whole phase: everything becomes mixable with runtime claims. The prediction goes to the candidate record with its proposed verification instead.
4. **Trusting test names.** A test named after a feature does not assert the feature's behavior. The gap analysis must read expectations, and its "insufficient" findings are often the most valuable rows in the backlog.
5. **Skipping the counter-evidence search.** A candidate without a recorded search for the guard/constraint/normalization that would refute it is a guess; validated runs showed both refuted candidates and dropped candidates are common and cheap to find.
6. **Resolving product ambiguity by fiat.** Choosing the implementation's behavior as the expected value converts an open product question into a silent normative test. The register exists so the decision is made by a human, explicitly.
7. **Letting "either outcome passes" wording survive.** It feels pragmatic and proves nothing. Each row needs one predetermined assertion and a class that interprets both pass and fail.
8. **Reconciling CSVs by comma-splitting.** Fields that legitimately contain commas make every naive count suspect; the validated run of this workflow caught real row-split defects this way.
9. **Accepting a parallel-clients "race test".** Against a single-worker server it exercises no interleaving at all; it will pass, and a pass that cannot fail proves nothing about the candidate either way.
10. **Treating a green race run as refutation.** Nondeterministic windows need synchronized starts and repetition; an all-green run is "no reproduction in N attempts" and the candidate stays open.
11. **Copying pilot or previous-target values.** Unit counts, scenario counts, category lists, severity distributions — every number and finding must come from this target's own source and reports.

## After this phase

- Review the reports against the checklist above, then route the **product-decision register** to whoever owns the product: each decision changes expected values of flagged characterization rows — nothing else needs to wait.
- The **prioritized test backlog** is the input contract for the test-generation phase (a later part of this workflow): each row is written to be directly implementable, with its test class, predetermined assertion, tier, engine and priority already assigned.
- The **bug-candidate inventory** is the triage list for defect confirmation: candidates that the next phase's tests confirm become confirmed defects; candidates refuted by their defect-reproduction or expected-failure rows are retracted with the recorded reasoning; candidates that stay green under race discipline remain open, never closed.
- Concurrency rows and other dynamic verifications execute only in the isolated Scenario B environment under that phase's own rules — never ad hoc.
- The analysis stays valid until the target's code, tests, dependencies or prior-phase reports change materially. Re-run the phase (fresh reports, fresh commit identity) rather than patching old reports by hand; a changed application is a new analysis, not an erratum.
- Do not start the next phase from this guide — each subsequent phase has its own prompt and guide (see the repository README for implementation status).
