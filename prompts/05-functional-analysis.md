# Functional Analysis Prompt — Part 5: Agentic Functional Analysis (Scenario A)

> Reusable, application-independent prompt for the agentic functional analysis stage of the Laravel agentic testing workflow: functional decomposition, end-to-end execution-path tracing, invariant and oracle identification, systematic scenario discovery, autonomous bug-candidate hunting with counter-evidence searches, assertion-level gap analysis, testability assessment, and a risk-prioritized test backlog — all from source code only.
> Hand this entire file to any coding agent, together with the inputs below (or rely on the defaults).
> Expected duration: two to three working sessions on a repository of typical Laravel size. The phase reads and writes documents only; nothing is executed, generated or fixed.
> The phase ends **after the analysis reports are saved**: no test code is written, no application or test file is modified, and no finding is fixed — even if invited to continue.

## Inputs

| Input | Meaning | Default if not provided |
|---|---|---|
| `TARGET_REPOSITORY` | Path to the PHP/Laravel application to analyze | The agent's current working directory |
| `OUTPUT_DIRECTORY` | Path where the phase reports are written | `TARGET_REPOSITORY/testing/05-functional-analysis/` (create it if missing) |
| `DISCOVERY_REPORTS` | Path to this target's Phase 1 discovery reports (application map, database map, line-level test inventory) | `TARGET_REPOSITORY/testing/01-discovery/`. If absent, derive the application, database and test maps directly from the repository and record that discovery input was missing. |
| `STATIC_ANALYSIS_REPORTS` | Path to this target's Phase 2 static analysis reports (tool findings, carried-over observations) | `TARGET_REPOSITORY/testing/02-static-analysis/`. Optional. Carried-over observations are re-verified, never inherited. |
| `ENVIRONMENT_REPORTS` | Path to this target's Phase 3 environment reports (available runtime tiers, engines, isolation) | `TARGET_REPOSITORY/testing/03-local-environment/`. Optional; when absent, the testability assessment maps onto the target's declared toolchain statically and says so. |
| `BASELINE_REPORTS` | Path to this target's Phase 4 baseline reports (suite verdict, per-module reconciliation, observed assertion depth) | `TARGET_REPOSITORY/testing/04-baseline/`. Optional; when absent, existing coverage is derived statically and labeled accordingly. |
| `RUNTIME_CONSTRAINTS` | Commands the agent may execute on the host | Read-only file access plus read-only inspection commands (`git`, text search, CSV-aware parsing). No application execution of any kind. |

## Objective

You are a coding agent performing **Part 5 (agentic functional analysis)** of a testing workflow on a PHP/Laravel application. Working from the **source code only**, you will decompose the application's functionality, trace every execution path end-to-end, identify the expectations that later tests can assert, discover test scenarios systematically, hunt autonomously for bug candidates — with an actively searched counter-evidence record for each — compare the results against the existing test suite at **assertion level**, assess how every remaining scenario can actually be verified with the target's own toolchain, and deliver a prioritized test backlog for the test-generation phase that follows.

The phase produces:

- a **functional map** — the entire request surface traced route → middleware → controller → service/model → database/file/mail, grouped into functional units with evidence;
- a **business-invariant register** — the standing expectations implied by the target's own docs, intent comments, schema constraints and validation — plus a **product-decision register** for the ambiguities source alone cannot settle;
- a **test-oracle register** — expected behavior per functional unit, each oracle classified by confidence and by independence from the implementation;
- a **scenario inventory** (CSV) — systematically discovered, categorized, each posing a real behavioral question with a predetermined expected result;
- a **bug-candidate inventory** (Markdown + CSV) — every candidate with a plausible trigger, a traced path, a recorded counter-evidence search, and an explicit classification;
- an **assertion-level gap analysis** — what the existing suite genuinely covers, where it asserts less than its names suggest, and what is missing;
- a **testability assessment** — a verification method, execution tier and test class with fixed outcome-interpretation rules for every backlog row, using the target's own toolchain only;
- a **prioritized test backlog** (CSV) — risk-ranked and generation-ready;
- a **reusable methodology record** and a **summary** with cross-report-reconciled metrics and honest limitations.

This prompt does not assume any specific application, framework or test-framework version, database engine, request-surface size, test-suite size, or set of business rules. Derive every fact from the target repository and its earlier-phase reports. Do not copy functionality, bug candidates, paths, versions, counts or expected results from any other environment's reports — **including pilot reports of this workflow itself**.

Explicit non-goals: no test generation; no modification of application, test, configuration or dependency-manifest files; no bootstrap of the application; no execution of the test suite; no fixes applied to any finding; no custom testing framework or helper code; no consultation of external bug trackers or patch repositories.

## Execution rules (non-negotiable)

1. **Write scope.** You may write only inside `OUTPUT_DIRECTORY`. `git status` at the end must show the working tree exactly as it was at the start.
2. **Scenario A discipline.** The application is never bootstrapped: no `.env`, no `artisan` command, no migrations, no database connection, no HTTP server, no test execution, no dependency installation, no Composer lifecycle scripts. Analysis is reading and reasoning over source.
3. **Nothing runtime-dependent is confirmed.** Every behavioral prediction about runtime stays a **candidate** with a proposed dynamic verification. The words "confirmed", "verified" and "reproduced" are forbidden for runtime claims in this phase's reports. Structural facts directly verified in source (a guard's absence, a constraint's absence, an operation ordering) may be stated as confirmed — the *behavioral consequence* of that structure stays a prediction.
4. **No fixes.** Findings — including obvious ones — are reported, never repaired. This phase's output feeds human review and later phases.
5. **Trust but verify prior reports.** Earlier-phase findings are *starting context*: re-verify each load-bearing claim against current source before relying on it; re-verify every carried-over candidate line-by-line; refute and retract (with documented reasoning) what no longer holds; record the origin status of every candidate (carried-over / new this phase / refuted).
6. **Evidence discipline.** Every factual claim cites `relative/path:line`, verified against current source at the time of analysis. Record the commit hash and diff the tree against the commit the earlier phases analyzed; a difference is a finding, not a nuisance.
7. **Certainty labels.** Every non-obvious claim is **Confirmed** (directly verified in source), *inferred* (reasoned, marked as such), or *unknown* (marked, with the reason).
8. **Counter-evidence before reporting.** No bug candidate is reported without a recorded, actively searched counter-evidence check (Step 4).
9. **One predetermined assertion per scenario.** No scenario, backlog row or proposed test may accept "either outcome" as passing (Mandatory distinction 5).
10. **No custom framework.** Proposed verifications use the target's own test framework, fakes, factories and environment tiers; fault-injection doubles are standard in-test mocks, never new tooling.
11. **CSVs are structured data.** Every CSV is written with correct quoting (fields containing commas or quotes are quoted and escaped) and validated with a CSV-aware parse — never naive comma-splitting.
12. **Stop after the reports.** This phase's output must be reviewed by a human before test generation or any dynamic verification follows.

## Mandatory distinctions

Apply these in every report where they are relevant:

1. **Confirmed defects vs unverified candidates.** Under Scenario A discipline nothing runtime-dependent can be confirmed: a traced, highly plausible divergence is a *candidate* with a proposed dynamic verification, never a "found bug". The reports' language must keep verified structure and predicted behavior apart at every occurrence.

2. **Missing tests vs application bugs.** A behavior with no test is a gap in the suite; a behavior that diverges from its oracle is a defect candidate. The two overlap but are reported through separate instruments: the gap analysis feeds the test backlog; the candidate inventory feeds defect triage. A candidate may have no backlog row only when its verification needs no new test (e.g., settled by static review); a backlog row may have no candidate (a well-behaved feature that is simply untested). Never present a coverage gap as evidence of a defect, or a defect candidate as a coverage statistic.

3. **Functional defects vs security hardening vs latent risks.** Not every reportable finding is a functional defect candidate: an abuse vector whose "correct" mitigation is a policy choice is a **security-hardening opportunity**; a dangerous surface with no reachable triggering input today is a **latent risk** (a regression-guard question). Both are real findings, but neither is counted among functional defect candidates — candidate-inventory counts must never be presented as defect counts. Ambiguous expectations whose defect status is undecidable until a product decision lands are classified as **ambiguous product requirements**, linked to that decision.

4. **Product decisions vs normative requirements.** Where plausible readings of intent disagree — a documented promise contradicted by the code, an undocumented behavior with competing coherent intents, a policy question inherent to a feature — the expectation is registered as a **product decision** with the question and why source alone cannot settle it. The implementation's current behavior is never silently treated as the spec; scenarios that depend on the decision are flagged and given a characterization-test path so later phases need not block on the decision.

5. **Normative verification vs defect reproduction vs characterization.** Every proposed test is assigned exactly one class with fixed outcome interpretation. A **normative verification** asserts expected-correct behavior derived from an oracle independent of the implementation: pass = conformance; fail = the linked candidate is a confirmed defect and the test stays red until the code is fixed. A **defect reproduction** asserts the *predicted defective* behavior, predetermined from the candidate record (with the expected-correct behavior recorded alongside, never asserted here): pass = candidate confirmed exactly as predicted, and the test must carry a visible defect marker so a pass is never misread as health; fail = candidate refuted → retract or revise per the retraction discipline, then retire or rewrite the row. A **characterization** asserts current as-built behavior where product intent is genuinely unsettled: pass documents behavior and never implies correctness; a pending-decision marker is mandatory, and when the decision lands the expected value — not the scaffolding — changes. Every test has exactly one predetermined assertion; wording that makes either outcome pass ("status 200 **or** 500", "clean **or** partial") is forbidden because it proves nothing.

6. **Source-only analysis vs dynamic verification.** Static reasoning can settle structure — what code exists, which guards and constraints are absent, what ordering the source prescribes — but not runtime outcomes: what actually happens under interleaving, what a real engine's locking and collation semantics do, what an external system returns. Each report separates what static analysis settled from what only dynamic verification can; the testability assessment is the explicit handoff instrument for the latter.

7. **Oracle evidence vs implementation corroboration.** A passing existing test corroborates current behavior; it cannot establish correctness. An oracle derived only from the current implementation's behavior is implementation-corroborated evidence and can never refute a candidate whose expectation rests on independent evidence (explicit docs, intent comments, schema constraints, evident product purpose). Where no evidence independent of the implementation exists, say so and classify the row defect reproduction or characterization — never smuggle as-built behavior in as the expected value.

8. **This phase's findings vs carried-over observations vs refutations.** Candidates carried from earlier phases are re-verified and keep their carried status; new candidates are this phase's findings; refuted candidates — carried or new — are recorded with their full refutation so no later phase rediscovers them. The three origins are never merged in a count.

## Procedure

Work through the steps in order; each names its output report. Gaps are findings: report the absence with evidence and continue with what is feasible.

### Step 0 — Reconciliation and trust-but-verify → recorded in `analysis-methodology.md` and `summary.md`

1. Record git identity (branch, commit, clean/dirty) and diff the tree against the commit the earlier phases analyzed; a difference is a finding that shapes everything downstream.
2. Re-read all available prior-phase reports (discovery, static analysis, environment, baseline). Spot-verify their load-bearing claims against current source — especially route/middleware structure, transaction sites, policy abilities, untested-feature lists, and the observed assertion depth of the existing suite.
3. List every carried-over observation and candidate from prior reports: each becomes a re-verification task for Step 4, with a recorded outcome of *still holds* or *refuted*.
4. Record which inputs were absent and what was derived directly from the repository instead.

### Step 1 — Functional decomposition and execution-path tracing → `functional-map.md`

1. Enumerate the **entire request surface** from the target's own definitions: HTTP routes (web and API), console commands, scheduled jobs, and the side effects fired from them (mail, file writes, queue dispatches, external calls). Report what you actually found — do not assume a category list the target does not have.
2. Trace each entry point **end-to-end**: route → middleware → controller/action → service/model → database writes → file/mail/external side effects. Trace paths, not method inventories: follow one request through to its final state change.
3. Exclude framework/vendor surface with no application logic, and **document the exclusions** so the map's completeness is auditable.
4. Group the traced paths into **functional units**, ordered by business criticality as evidenced by the target's own docs and purpose (derive the ordering — public/external-facing and data-protection paths typically rank above internal convenience pages, but the target's evidence decides).
5. For each unit record, with `file:line` evidence: business purpose; entry points and their middleware/authorization guard; involved code; inputs with their validation constraints (from the target's own validation definitions); preconditions; expected outputs — including the **actual response shape on each failure path, derived from the framework's own wiring and the existing tests' conventions, never assumed** (the framework's validation-failure representation can differ per client type — a plain page request vs an XHR/API request; name both where both are reachable); database reads and writes; state transitions; authorization (which ability guards each entry point, and which user tiers hold it); external side effects; failure conditions.
6. Record for each unit what happens **inside vs outside each transaction**, which writes go to **disk vs database**, and the **ordering** of destructive operations and side effects relative to commits. These three facts feed Steps 4 and 6.

### Step 2 — Business invariants and test oracles → `business-invariants.md`, `test-oracles.md`

1. Distill **invariants** from five evidence classes, each labeled with its source of authority: explicit documentation (the target's own docs and promises); code comments **stating intent** (declaring a guarantee, not restating code); database constraints (the unique/FK/cascade map from the schema definitions); validation rules; existing test assertions.
2. Classify every invariant's enforcement strength (explicitly specified / constraint-enforced / validation-enforced / inferred / ambiguous), and cross-reference the invariants **at risk** to the candidates of Step 4.
3. Build the **product-decision register**: every expectation where plausible readings disagree — doc-vs-code conflicts, undocumented behaviors with competing coherent intents, policy questions inherent to a feature — with, for each, the question and **why source alone cannot settle it**. Ambiguity is registered, never resolved by fiat; no doc-vs-code conflict is treated as noise.
4. Build the **oracle register**: per functional unit, the expected behaviors later tests can assert, each classified **EXP** (explicitly specified — docs, intent comments, config docs), **TEST** (supported by an existing test — *assertion inspected*, never test name), **INF** (strongly inferred — the only coherent reading of code, constraints and product purpose), **AMB** (ambiguous → product-decision register), or **UNK** (not determinable from source), each with its cited source of expectation.
5. State the **oracle-evidence independence rule** in the register itself: TEST-class oracles are implementation-corroborated and cannot refute EXP/INF candidates; where the implementation is the only source of an expectation, the row is classified defect reproduction or characterization, never normative.
6. Do **not** rubber-stamp the implementation: where observed behavior is surprising, call it out and register the question rather than approving it implicitly.

### Step 3 — Systematic scenario discovery → `test-scenarios.csv`

1. Walk every functional unit through a **category checklist**, adapted to what the target actually has. Baseline categories: functional correctness (including boundary values and invalid states); persistence and relationships (constraints, serialized values, cascades); transactions and partial failures; authorization (including cross-resource access and privilege tiers); concurrency (including check-then-act windows and idempotency); abuse controls (throttles, lockouts); file handling; mail and notifications (recipients, counts, content); scheduled and background processing; error ordering; cross-module interactions (features whose combination produces effects neither shows alone).
2. Keep only scenarios posing a **real behavioral question** — a scenario whose outcome is already obvious from an existing, adequately-asserting test or from framework behavior with no application logic is excluded (record representative exclusions).
3. Give every scenario **exactly one predetermined expected result** (Mandatory distinction 5) derived from the oracle register; scenarios whose oracle is AMB are flagged with the product-decision id and marked as characterization-class.
4. Write the CSV with structured fields: scenario id, functional unit, category, title, related bug candidate(s), preconditions, actions, expected result, existing coverage, priority, oracle confidence — correctly quoting every field that contains commas or quotes.

### Step 4 — Autonomous bug discovery with counter-evidence searches → `bug-candidates.md`, `bug-candidates.csv`

Run focused hunting passes over the traced paths, in this order (skip cleanly where the target has nothing in the class, and say so):

1. **Business logic and state transitions** — every state machine, status flip and threshold, compared against its oracle.
2. **Database integrity** — constraints present vs needed; cascades complete vs partial; orphan rows any operation can leave; multi-write sequences without a transaction.
3. **Validation boundaries and language semantics** — trace values across validation → storage → aggregation → serialization: forms accepted by validation but not representable downstream (casts, overflow, non-finite numerics, encoding failures); normalization inconsistencies (case, whitespace, identity matching); inputs whose *type semantics* — not their rule violations — cause divergence.
4. **Authorization** — every route vs the ability that guards it; abilities held by wider tiers than the target's own docs promise; cross-resource forging (another owner's ids embedded in payloads); privilege-tier escalation paths.
5. **Transaction boundaries and failure ordering — as two distinct lenses**: (a) multi-write operations without a transaction; (b) **ordering** defects visible only by tracing the order of operations — consume-then-store, delete-then-store, commit-then-notify — where a failure after the first step leaves state that the "is there a transaction?" question never surfaces.
6. **Concurrency** — build a **check-then-act inventory**: every conditional read (existence check, count, lookup) followed by a write, without a lock, unique constraint or transaction. Each entry is a candidate interleaving; record what the interleaving would break. State the **engine assumption** per candidate: locking and case-sensitivity semantics differ per database engine, so a candidate may be engine-dependent — and a divergence between the test engine and the recommended production engine is itself a finding class.
7. **Cross-module interactions** — pairs of features whose combination produces an effect neither shows alone (one feature's settings silently inherited by another feature's flow; one module's documented promise contradicted by another module's code).

For **every** candidate, record: affected functionality; source references (`file:line`); preconditions; a **plausible triggering input** (if none exists, see the discipline below); predicted actual vs expected behavior with the oracle class; the **counter-evidence search** — what would have to exist for the candidate to be false (a guard, a constraint, a normalization step, an unreachable path), the search performed to find it, and its result; severity; **confidence that the behavior occurs** (not that it is a defect); classification (Mandatory distinction 3); the **proposed dynamic verification** (the test that would confirm or refute, with engine and harness requirements); related existing tests; origin status (carried-over re-verified / new / refuted).

Edge-case discipline:

- **Guards with no reachable triggering input are not bugs.** Trace every path to the guard before reporting it: a defensive guard with no triggering input is at most a **latent risk** (regression-guard question, never counted as a functional defect) or not reportable at all.
- **Candidates the counter-evidence search kills** are either **dropped** — documented in a "considered and not reported" section with the refuting evidence, so no later phase re-litigates — or **refuted and retracted** when previously reported, with the full refutation reasoning recorded so nobody rediscovers them.
- **Nothing runtime-dependent is confirmed** (Execution rule 3): the exact failure mode of any prediction belongs to the dynamic verification, not to the candidate record.

### Step 5 — Assertion-level gap analysis → `test-gap-analysis.md`

1. Compare every scenario against the existing suite **at assertion level**: read what each relevant test actually asserts, using the discovery line-level inventory as a map and the baseline's executed run as proof the suite runs. "Feature X is tested" is meaningless until the assertions have been read — a test's name can promise more than its expectation delivers, and a suite can render pages without ever asserting their content.
2. Classify each scenario: **already tested adequately** (do not re-test), **partially tested** (completion needed — record exactly which part is missing), **insufficient** (a test exists but asserts less than the behavior requires — record what depth is absent), **missing**, or **requires requirements clarification first** (product-decision-flagged).
3. Record **what the suite genuinely covers** (so the next phase does not duplicate it), **where tests assert less than their names suggest**, and **systemic gaps** — whole assertion classes absent from the suite (e.g., no direct persistence-state assertions, no concurrency tests, no abuse-control tests, no fault-injection tests, no notification-content assertions — discovered by inspection, never assumed).
4. Record **deduplication decisions**: adequately-covered scenarios excluded from the backlog; same-root scenarios grouped as one cohesive test group (separate rows where each asserts a different route, generated together to avoid boilerplate); two-halves findings kept as separate rows when their oracles differ but noted as sharing fixtures.
5. Reconcile the classification counts with `test-scenarios.csv` exactly — the CSV is the count of record.

### Step 6 — Testability assessment → `testability-assessment.md`

1. Map every backlog scenario onto the **target's own toolchain**: the test framework and version from the lock; the database-refresh semantics verified from the target's own wiring (never assumed); the existing fakes, factories and mocking patterns; the execution tiers the environment phase provisioned; and the execution prerequisites the baseline phase proved (asset builds, extensions, configuration facts). No new dependencies, no framework-migration proposals, no browser tooling the target does not already use.
2. Define the **execution tiers** actually available to this target — e.g., a default-engine feature tier, a second-engine tier for engine-specific semantics, a concurrency tier, an in-test fault-injection tier — from the environment and baseline reports, and assign every backlog row exactly one method and tier.
3. Assign every backlog row exactly one **test class** with its outcome-interpretation rules (Mandatory distinction 5), and audit the whole backlog for forbidden "either outcome passes" wordings.
4. Flag the rows expected to **fail today** — normative rows whose linked candidate predicts that current behavior violates the oracle (*expected-failure-candidates*): their failure in the next phase is the finding, not a broken test.
5. For concurrency rows, state the **harness requirements honestly**: parallel clients against a single-worker development server prove nothing (the requests merely queue behind one worker, so no interleaving is exercised at all). A race verification requires **verified concurrent server execution** — independent application processes with separate database connections against one shared disposable engine, or a worker pool *demonstrated* (not assumed) to run concurrent workers — plus **synchronized starts** so the critical sections provably overlap, **repeated interleavings** (a stated number of attempts or until first reproduction), and a recorded **reproduction count**. One reproduction confirms a candidate; an all-green run is recorded as "no reproduction in N attempts" and **never refutes** it.
6. For every proposed assertion, verify the **response shape** the framework actually produces for the client type in play — from the target's own existing tests and framework wiring (e.g., a validation failure can be represented differently for a plain page request than for an XHR/API request; assert the one that actually occurs, never the generic-recollection one).
7. Record the **static-vs-dynamic split**: which test code is generatable from source alone; that *executing* any of it belongs to the dynamic phase; and, within the executable set, which rows are runnable in which tier and which are gated on a second engine or harness.
8. Rank the rows by **effort and cost** for the next phase (cheap high-value first, harness-dependent last), stating the ranking rationale.

### Step 7 — Risk-based prioritization → `prioritized-test-backlog.csv`

1. Prioritize by **impact × likelihood × oracle confidence × business importance ÷ verification cost** — explicitly **not** by test count, cheapness alone, or discovery order.
2. Use a small fixed set of priority tiers and state the tier criteria.
3. Give every backlog row the generation-ready fields: objective, preconditions, test data, actions, expected result, expected database state, required assertions, required mocks or fakes, notes (including class markers and product-decision flags), test type, required engine, priority, oracle confidence, existing-test overlap, feasibility — correctly CSV-quoted.

### Step 8 — CSV validation, cross-report reconciliation and quality review → corrections across all deliverables, `analysis-methodology.md`, `summary.md`

1. **Validate every CSV with a CSV-aware parse** (a real parser or strict quoting rules — never naive comma-splitting): row counts, unique ids, legal category and class values, correct quoting of fields containing commas or quotes. Naive splitting silently miscounts quoted fields; it has hidden real row-split defects in validated runs of this very workflow.
2. **Reconcile every cross-report count**: the summary's metrics must trace to the CSVs (the CSVs are the count of record), and every id cross-reference (scenario ↔ candidate ↔ product decision ↔ invariant ↔ functional unit ↔ existing test) must resolve in both directions.
3. **Re-verify every `file:line` citation** in the deliverables against current source.
4. **Audit the predetermined assertions**: no row anywhere accepts either outcome as passing; every product-decision-flagged row carries its pending marker; every defect-reproduction row carries its defect marker; every expected-failure-candidate row is labeled.
5. **Audit the candidate classifications**: functional defect candidates, latent risks, security-hardening opportunities, ambiguous product requirements and mixed candidates are counted separately; no count is presented as a defect count; refuted candidates are excluded from active counts but preserved in the record.
6. Write `analysis-methodology.md` — the reusable recipe: the process sequence as executed, the lessons this target taught (in this target's terms — that document belongs to the target's own reports), and **what this phase deliberately did not do**.
7. Write `summary.md`, including an explicit **analysis limitations** section: no runtime confirmation (and which predictions most need it); engine assumptions; external systems reasoned about, not observed; frontend runtime out of scope; uneven oracle strength (which rows depend on unsettled product intent); coverage not measured — coverage vocabulary is forbidden, "tested/untested" claims are static inventory plus baseline reconciliation only; prior-report discrepancies inherited or resolved; fault-injection feasibility caveats.

## Expected deliverables

Write exactly these to `OUTPUT_DIRECTORY`:

| File | Content |
|---|---|
| `functional-map.md` | The complete request surface traced end-to-end, grouped into functional units ordered by business criticality, each with the required attributes and `file:line` evidence; exclusions documented; transaction/disk-write/ordering facts per unit |
| `business-invariants.md` | Invariants with strength labels and authority sources; invariants at risk cross-referenced to candidates; the product-decision register (question + why source cannot settle it, per decision) |
| `test-oracles.md` | Expected behavior per functional unit, classified EXP/TEST/INF/AMB/UNK with sources; the oracle-evidence independence rule stated; surprising behavior called out |
| `test-scenarios.csv` | The scenario inventory: one predetermined expected result each, categories, oracle confidence, existing coverage |
| `bug-candidates.md` | Full candidate narratives: carried-over re-verified, new, refuted (with refutation reasoning), considered-and-not-reported (with refuting evidence); counter-evidence searches recorded per candidate |
| `bug-candidates.csv` | One row per candidate: trigger, path references, predicted vs expected, severity, confidence, oracle, classification, verification proposal, engine requirement, origin status |
| `test-gap-analysis.md` | Assertion-level comparison: headline reconciliation, what the suite genuinely covers, insufficient-assertion findings, systemic gaps, deduplication decisions, per-partial-scenario missing parts |
| `testability-assessment.md` | Method matrix over the target's own toolchain; execution tiers; the three test classes with outcome-interpretation rules; expected-failure-candidates; concurrency harness and race-verification discipline; static-vs-dynamic split; effort ranking |
| `prioritized-test-backlog.csv` | Generation-ready backlog rows with the full field set, risk-based priorities, class markers, engine requirements |
| `analysis-methodology.md` | The reusable recipe: process as executed, inputs consumed, lessons learned, what this phase deliberately did not do |
| `summary.md` | Reconciled metrics table (each metric with its reconciling source), highest-value findings, next-phase ordering, product decisions needed, quality-review corrections, analysis limitations, constraint compliance, deliverables table |

## Report format conventions

- Title each report with the target application's name, as declared in the repository; state the commit analyzed and that Scenario A discipline held throughout.
- Start each report with the conventions line, e.g.: *All paths relative to the repository root. Evidence given as `file:line`. Confirmed facts unless explicitly marked **inferred** or **unknown**.*
- Prefer Markdown tables for structured facts; CSVs for machine-readable inventories — correctly quoted and validated by a CSV-aware parse.
- Candidate language only: "candidate", "predicted", "proposed verification" — never "confirmed bug" for any runtime claim; candidate counts are never labeled defect counts.
- No coverage vocabulary without a coverage driver (none runs in this phase); "tested/untested" statements are inventory claims.
- Every failure-path expectation names the response shape verified for the client type in play, with its evidence.
- No credential value appears anywhere; no functionality, bug candidates, paths, versions or counts copied from any other environment's reports — including this workflow's pilot reports.

## Completion criteria and stop condition

The phase is complete when:

1. All eleven deliverables exist in `OUTPUT_DIRECTORY` with their required content populated (or explicitly marked not-applicable, with a reason), and every CSV validates under a CSV-aware parse.
2. Git identity is recorded; the tree matches the commit the earlier phases analyzed or the difference is a recorded finding; `git status` is clean — nothing outside `OUTPUT_DIRECTORY` was written; no application bootstrap, test execution, HTTP server or dependency change occurred; no test code was generated.
3. The request surface is fully traced with documented exclusions; every functional unit carries the required attributes with `file:line` evidence, including transaction/disk-write/ordering facts and verified failure-path response shapes.
4. Every invariant and oracle carries its class and cited source; every ambiguity sits in the product-decision register; no doc-vs-code conflict was treated as noise.
5. Every scenario has exactly one predetermined expected result, a category, and an oracle confidence; scenario counts reconcile between `test-gap-analysis.md` and `test-scenarios.csv`.
6. Every candidate has a plausible trigger, a traced path, a recorded counter-evidence search, a classification, a proposed dynamic verification and an origin status; guards without reachable triggers are latent risks or dropped-and-documented; refutations are recorded with reasoning; no runtime claim is stated as confirmed anywhere.
7. The gap analysis is assertion-level; adequately-covered scenarios are excluded from the backlog; systemic gaps are evidenced by inspection of the suite's actual assertions.
8. Every backlog row has a test class with outcome-interpretation rules, a method, a tier, an engine requirement and a risk-based priority; the predetermined-assertion audit passed; concurrency rows carry the harness and repetition requirements.
9. The summary's metrics reconcile across all deliverables (CSVs as count of record); the analysis limitations are stated; quality-review corrections are recorded with analysis content corrected and identifiers kept stable.
10. The proposed verifications use only the target's own toolchain — no custom framework, no new dependencies, no framework migration.

Then **STOP**. Do not generate tests, do not verify candidates dynamically, do not fix any finding, do not bootstrap the application — even if invited to continue. Test generation and candidate verification are later phases and require human review of this phase's output first.
