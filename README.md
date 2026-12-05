# Laravel Agentic Testing Workflow

A reusable, application-independent testing workflow for PHP/Laravel applications, built entirely from existing static analysis, automated testing and agentic AI tooling.

## Project objective

This repository is a collection of reusable prompts, guides, configurations and report templates that let any capable coding agent test a PHP/Laravel application using the application's **own** existing toolchain — static analyzers, security scanners, test frameworks, coverage and mutation tooling.

It is **not** a custom testing framework. Nothing here is installed as a dependency, imported by application code, or executed as automation scripts. The deliverables are documents: a prompt tells an agent what to discover and how to report it; a guide tells a human how to run, review and act on the results.

Everything is written to be:

- **Application-independent** — no prompt, guide or template assumes a specific application, Laravel version, database engine, or dependency set. Discovery determines those facts per target.
- **Agent-independent** — prompts are self-contained instructions with explicit inputs and defaults, usable by any coding agent that can read files and run read-only shell commands.

## Quick start

This repository is an **agent-executed methodology**, not a standalone testing framework and not automation software: a coding agent reads these documents and executes them against your application, using the application's own toolchain. One starting instruction is enough — the agent does not need a separate prompt per stage.

### Prerequisites

- A composer-based PHP/Laravel application with readable source, at a known commit. A runnable isolated environment is optional — the profile decides what runs.
- A coding agent that can read files and run shell commands, started **in the target application's directory**.
- This workflow repository, anywhere the agent can read it — outside the target project is fine and changes nothing.

### The single starting instruction

From the target application's directory, give the agent this one message (edit only the repository path):

```
Read /path/to/laravel-testing-workflow/START.md and run the workflow it defines on this repository — the current working directory is the target application. Follow its steps exactly. First read /path/to/laravel-testing-workflow/AGENTS.md and obey it throughout, wherever the workflow repository happens to live. Use the workflow configuration if one exists, otherwise safe defaults recorded for my review. Continue automatically between stages within the boundaries the workflow defines, stop for approval whenever the workflow requires it, and produce the final report when the workflow finishes or reaches a blocking condition.
```

`START.md` is the entry point: it identifies the target, reads the configuration or records safe defaults, detects the environment, initializes or resumes `workflow-state.json`, loads **only** the current stage's prompt and guide from the `WORKFLOW.md` registry, executes under the persistent rules in `AGENTS.md`, validates the stage's quality gates, updates the state, and continues automatically to the next eligible stage until the final report or a blocking condition. No other user prompt is required per stage.

### Optional multi-agent mode (native OpenCode agents)

The same workflow can run through native OpenCode agents: a `laravel-orchestrator` primary agent that owns state, approvals and quality-gate validation, delegating bounded tasks to three subagents — `laravel-analyst` (read-only analysis), `laravel-tester` (assigned test authoring/execution in the authorized disposable environment) and `laravel-reviewer` (independent read-only review). Operation is still driven by **one starting instruction**; `MULTI-AGENT.md` defines the task-envelope/return protocol, permission boundaries (with every enforcement limitation documented — prompt-level restrictions are never claimed as sandboxing), parallelism rules, budget tiers and portable installation. The configuration default is ordinary multi-agent operation (`multi_agent.enabled: true`, standard budget profile); single-agent operation remains the always-available fallback (disabled configuration, missing agent installation, or exhausted delegation budget).

Setup (one-time, per target or global; never automatic): install the four agent definitions from `.opencode/agents/`, select the `laravel-orchestrator` agent, then give it the single multi-agent initiation prompt — exact commands and the prompt are in `MULTI-AGENT.md` §9–10. Multi-agent operation is **implemented but not yet validated through an integrated live trial**.

### Available profiles

| Profile | When it applies | What runs |
|---|---|---|
| `source-only` | No runnable environment | Discovery, static analysis, functional analysis, bug-candidate identification, test generation, static quality review, final **source-only** report. No bootstrap, no runtime claims. |
| `runtime` (default) | Isolated runnable environment exists | The source-only chain plus environment verification, baseline testing, execution, failure adjudication, bounded iterative improvement; optional concurrency, coverage and mutation work; final report. |
| `research` | Explicit opt-in | The runtime chain plus optional controlled bug-discovery experiments and extended repeatability measurements. Controlled bug injection is never enabled by default and requires an explicit recorded approval. |

Scenario A below maps to `source-only`; Scenario B maps to `runtime`.

### Execution modes

| Mode | Behavior |
|---|---|
| `step-by-step` | The agent stops after every stage and waits for you. |
| `semi-autonomous` (default) | The agent continues automatically unless a material blocker or an approval requirement occurs. |
| `autonomous` | The agent continues within the explicitly pre-approved safe boundaries of the configuration; every approval gate in `AGENTS.md` still stops it. |

### Resumption

A new agent session reads `testing/workflow-state.json` (in the target project), re-reads `AGENTS.md`, and resumes from the first unfinished eligible stage using the saved checkpoint summaries — completed stages are never repeated unless their inputs changed materially. Give the agent the same starting instruction; it will resume rather than restart.

### Output locations

All application-specific artifacts live in the **target project's** `testing/` tree (configurable): per-stage reports with raw evidence under numbered directories (`testing/01-discovery/` … `testing/10-controlled-bug-discovery/`), the final report under `testing/final-report/`, and the persistent state at `testing/workflow-state.json`. This repository stays reusable documents only.

### Safety boundaries (summary)

The binding rules are in `AGENTS.md`: application business logic is never modified by default (defects are reported with proposed fixes; each fix needs a separate recorded authorization); production databases are never accessed; credentials are never exposed; destructive operations run only in verified disposable environments; nothing is committed or pushed automatically; evidence is preserved verbatim and results are never fabricated. A passing suite is never reported as correctness, and a green race run never refutes a race candidate.

### Current validation status (summary)

Parts 1–6 and the first execution sub-parts 7.0–7.2 are implemented **and pilot-validated end-to-end**. Parts 7.3–7.11 and the entry-point layer (`START.md`, `WORKFLOW.md`, templates, profiles/modes) are **implemented methodology, not yet experimentally validated** — reports they produce must be read accordingly. See *Current implementation status* below for the detailed table.

## Testing scenarios

The workflow defines two testing scenarios. Both start from the **same discovery process** and share **the same generated test artifacts**: tests written under Scenario A are executed and refined under Scenario B. (The execution profiles above generalize the two scenarios: Scenario A is the `source-only` profile, Scenario B the `runtime` profile.)

### Scenario A — Source code only

Analysis of the repository **without bootstrapping the application**: no `.env`, no migrations, no `artisan` commands, no running app, no database.

Activities:

- Static analysis (syntax and type-level)
- Security analysis (SAST and dependency advisories)
- AI-based functional analysis (flow tracing, behavior mapping)
- Potential bug discovery (labeled as candidates, never confirmed)
- Automated test generation without application bootstrap (generated tests remain unverified until executed in Scenario B)

### Scenario B — Local test environment

Dynamic testing in an **isolated, bootable local environment** (never production).

Activities:

- Baseline execution of the application's existing test suite (before any new testing)
- Dynamic functional testing
- HTTP and integration testing
- Database and data integrity testing
- Transaction and concurrency testing
- Iterative agentic testing (generate → run → refine)
- Coverage and mutation testing

### Shared discovery (Phase 1)

Both scenarios are preceded by a read-only discovery phase that produces eight evidence-based reports covering the technology inventory, application map, database map, existing test inventory, feasibility of each scenario, recommended tools, and a summary. Discovery output is the single source of truth for everything that follows.

## Supported application types

- **Laravel applications of any version** — monolithic web apps, API-only applications, Inertia/SPA hybrids, apps with or without an existing test suite, with or without a committed lock file, on any configured database engine.
- **Other composer-based PHP applications** — the workflow applies where the concepts map (routes, migrations, models, test framework); steps that are Laravel-specific degrade gracefully and the discovery prompt reports what it actually found rather than what it expected.

Out of scope: applications whose source code is not available, and non-PHP applications. Frontend code is in scope only insofar as backend behavior and test design depend on it.

## General testing workflow

| Phase | Name | Environment | Status |
|---|---|---|---|
| 1 | Discovery (shared by both scenarios) | Read-only, no bootstrap | **Implemented** — `prompts/01-discovery.md`, `guides/01-discovery.md` |
| 2 | Scenario A | Source code only, no bootstrap | **Static analysis stage implemented** — `prompts/02-static-analysis.md`, `guides/02-static-analysis.md`; functional analysis implemented as Part 5; test generation implemented as Part 6 |
| 3 | Scenario B | Isolated local test environment | **Environment preparation stage implemented** — `prompts/03-local-environment.md`, `guides/03-local-environment.md` |
| 4 | Scenario B | Isolated local test environment (tests executed) | **Baseline suite execution stage implemented** — `prompts/04-baseline.md`, `guides/04-baseline.md`; dynamic test refinement and coverage/mutation validation implemented as Parts 8–9 |
| 5 | Scenario A (revisited) — agentic functional analysis | Source code only, no bootstrap (all prior reports consumed) | **Functional analysis stage implemented** — `prompts/05-functional-analysis.md`, `guides/05-functional-analysis.md` |
| 6 | Scenario A — automated test generation | Source code only, no bootstrap (all prior reports consumed) | **Test generation stage implemented** — `prompts/06-test-generation.md`, `guides/06-test-generation.md`; execution, adjudication and defect confirmation implemented as Part 7 |
| 7 | Scenario B — test execution | Isolated local test environment (generated tests executed) | **Implemented** — `prompts/07-test-execution.md`, `guides/07-test-execution.md`; sub-parts 7.0–7.2 pilot-validated, 7.3–7.7 implemented but not yet validated |
| 8 | Scenario B — iterative agentic testing | Isolated local test environment | **Implemented, not yet validated** — `prompts/08-iterative-testing.md`, `guides/08-iterative-testing.md` |
| 9 | Scenario B — coverage and mutation testing (conditional) | Isolated local test environment | **Implemented, not yet validated** — `prompts/09-coverage-mutation.md`, `guides/09-coverage-mutation.md` |
| 10 | Research — controlled bug discovery evaluation (optional, approval-gated) | Disposable isolated worktree | **Implemented, not yet validated** — `prompts/10-controlled-bug-discovery.md`, `guides/10-controlled-bug-discovery.md`; never run during ordinary application testing |
| 11 | Final evaluation (all profiles) | Whatever the profile executed | **Implemented, not yet validated** — `prompts/11-final-report.md`, `guides/11-final-report.md` |

Outline of the full lifecycle:

1. **Discovery (Phase 1).** A coding agent statically analyzes the target repository and its host toolchain, and produces eight discovery reports with `file:line` evidence. Nothing is installed, executed or modified.
2. **Scenario A (Phase 2).** Static analysis, security scanning and AI-based functional analysis run against source only, using tools verified during discovery to work without bootstrap. The **static analysis stage is implemented**: syntax lint, SAST scanning, lock-file dependency audit and type-level analysis execute with every raw output preserved and every finding classified; a detection gate separates framework-agnostic analyzer configurations (strict) from bootstrap-dependent ones (kept as labeled supplementary evidence). Candidate tests are generated in a later stage following the target's own conventions. All findings remain *potential*.
3. **Scenario B (Phase 3).** An isolated environment is provisioned per the feasibility report. The **environment preparation stage is implemented**: PHP/Composer compatibility is assessed from the complete lock, a test-only container runtime is built when the host lacks a toolchain, dependencies are installed from the committed lock with lifecycle scripts reviewed first, an isolated test configuration is created (never overwriting an existing `.env`), the default test database is preserved, an optional disposable second engine is added for engine-specific semantics, and the application bootstrap and test discovery are verified — with zero tests executed. Baseline suite execution follows in Phase 4, after human review of the environment reports.
4. **Scenario B (Phase 4).** The existing suite is executed as committed to establish a real baseline — never assumed green. The **baseline suite execution stage is implemented**: the Phase 3 environment is reused unchanged after a read-only preflight (including inspection of the target's own CI pipeline as the environment-parity checklist, and a probe of the resolved test configuration under the harness's own environment variables), the suite runs sequentially with every run's stdout, stderr, exit code, wall time and machine-readable results preserved in separate per-attempt logs, every unsuccessful test is classified (environment vs test configuration vs test defect vs application defect) before anything is fixed, only environment-level blockers are remediated — one recorded change and one retry run each, justified by the target's own evidence (CI steps, lock requirements and suggestions, image contents) — the final baseline is repeated identically for a stability verdict scoped to the runs observed, the executed inventory is reconciled against the static discovery inventory, and any second-engine baseline is executed and reported separately. A green baseline is recorded as "the application matches what its own tests assert today" — never as verified correctness or coverage. Dynamic test refinement and coverage/mutation validation follow in later parts, after human review of the baseline reports.
5. **Scenario A, revisited (Part 5).** With all prior reports as inputs, a coding agent performs **agentic functional analysis** on the source only — no bootstrap, nothing executed. The **functional analysis stage is implemented**: the entire request surface is traced end-to-end into functional units; business invariants and test oracles are registered with explicit confidence classes, ambiguous expectations going to a product-decision register instead of being silently encoded as spec; test scenarios are discovered systematically by category, each with exactly one predetermined expected result; bug candidates are hunted in focused passes (business logic and state transitions, database integrity, validation boundaries and language type semantics, authorization, transaction boundaries and failure ordering, check-then-act concurrency, cross-module interactions), each candidate requiring a plausible trigger, a traced path and an actively searched counter-evidence record — and an explicit classification (functional defect candidate, latent risk, security-hardening opportunity, ambiguous product requirement, refuted); the gap analysis compares scenarios against the existing suite at **assertion level**; a testability assessment assigns one of three test classes with fixed outcome-interpretation rules (normative verification, defect reproduction, characterization) and maps every backlog row onto the target's own toolchain and environment tiers; and a risk-prioritized, generation-ready test backlog is delivered, validated with CSV-aware parsing and reconciled across all reports. Every runtime-dependent finding remains a *candidate* with a proposed dynamic verification.
6. **Scenario A — automated test generation (Part 6).** With the Part 5 backlog as the input contract, a coding agent **generates the actual tests in the target's own framework** — still from source only, nothing executed. The **test generation stage is implemented**: the target's own testing conventions (wiring, refresh/isolation semantics, fixture and assertion idioms) are discovered and verified against the installed vendor tree rather than assumed; binding generation rules, oracle/outcome semantics per test class (normative, defect reproduction, characterization — with expected-failure-candidates, mixed-row splitting and the adjudication protocol the execution phase must follow), test organization, static quality gates and a risk-based batch plan are fixed before any code exists; every backlog scenario is assigned to exactly one batch derived from that target's own backlog — never a fixed scenario list — and tests are generated batch by batch with every planned assumption re-verified against source (mechanisms replaced, oracles corrected, rows split or deferred rather than forced); persistence, cascade, rollback, fault-injection (with pre-fault evidence captured inside the fault double), authorization, validation-boundary, aggregation, notification and dataset-boundary tests are written in the suite's own style with scenario and candidate traceability; concurrency rows get a genuinely multi-process battery — independent worker processes with separate connections against a shared disposable database, a fail-closed safety gate, an external preflight documented but never executed, synchronized attempts with a valid/invalid/reproduced/timeout ledger, and all-green recorded as "no reproduction in N valid attempts", never refutation; an independent final review re-reads every declaration against source (hunting tests that could pass vacuously), recalculates and reconciles every count across the CSVs, and delivers the execution-blocker register and the Scenario B handoff plan. Every generated test remains a **statically reviewed artifact** with runtime status `not-run`.
7. **Iteration.** Findings from either scenario feed back into the backlog; Scenario A candidates that need runtime confirmation flow into Scenario B; findings recorded during the baseline (potential application or test defects) flow into the backlog rather than being fixed in place.

The static analysis, functional analysis and automated test generation stages of Scenario A, and the environment preparation and baseline suite execution stages of Scenario B, are implemented and have each been validated end-to-end on a pilot application — as have the first three execution sub-parts of Part 7 (environment revalidation, controlled transfer and the initial unchanged execution, Parts 7.0–7.2). The later runtime stages — failure adjudication, the second-engine preflight, the concurrency positive control, race execution and the execution summary (Parts 7.3–7.7), iterative agentic testing (Part 8), coverage and mutation testing (Part 9), the controlled bug-discovery evaluation (Part 10) and the final report (Part 11) — are **implemented methodology that has not yet been experimentally validated end-to-end**; see status below. The stage documents themselves are the binding contract for those parts, and their outputs must be read with that validation status in mind.

## Repository structure

```
laravel-testing-workflow/
├── README.md                       # This file
├── START.md                        # Single entry point — the one instruction to give the agent (single- and multi-agent)
├── AGENTS.md                       # Persistent agent rules — safety, evidence integrity, approval gates, delegation rules
├── WORKFLOW.md                     # Stage registry — profiles, dependencies, quality gates, transitions, delegation map
├── MULTI-AGENT.md                  # Native OpenCode multi-agent protocol — envelopes, permissions, budgets, installation
├── .opencode/agents/
│   ├── laravel-orchestrator.md     # Primary agent — state, approvals, delegation, verification, final report
│   ├── laravel-analyst.md          # Read-only analysis subagent (Parts 1, 2, 5)
│   ├── laravel-tester.md           # Test subagent — assigned paths only, authorized disposable environment (Parts 4, 6–9)
│   └── laravel-reviewer.md         # Independent read-only review subagent (no edits, no shell)
├── prompts/
│   ├── 01-discovery.md            # Phase 1 discovery prompt (implemented, pilot-validated)
│   ├── 02-static-analysis.md       # Phase 2 static analysis prompt (implemented, pilot-validated)
│   ├── 03-local-environment.md     # Phase 3 isolated local test environment prompt (implemented, pilot-validated)
│   ├── 04-baseline.md              # Phase 4 baseline suite execution prompt (implemented, pilot-validated)
│   ├── 05-functional-analysis.md   # Part 5 agentic functional analysis prompt (implemented, pilot-validated)
│   ├── 06-test-generation.md       # Part 6 automated test generation prompt (implemented, pilot-validated)
│   ├── 07-test-execution.md        # Part 7 test execution prompt (7.0–7.2 pilot-validated; 7.3–7.7 implemented, not yet validated)
│   ├── 08-iterative-testing.md     # Part 8 iterative agentic testing prompt (implemented, not yet validated)
│   ├── 09-coverage-mutation.md     # Part 9 coverage and mutation testing prompt (conditional; implemented, not yet validated)
│   ├── 10-controlled-bug-discovery.md # Part 10 research evaluation prompt (optional, approval-gated; implemented, not yet validated)
│   └── 11-final-report.md          # Part 11 final report prompt (implemented, not yet validated)
├── guides/
│   ├── 01-discovery.md … 06-test-generation.md      # Guides for Parts 1–6 (implemented, pilot-validated)
│   ├── 07-test-execution.md        # Part 7 guide (7.0–7.2 pilot-validated; 7.3–7.7 implemented, not yet validated)
│   ├── 08-iterative-testing.md    # Part 8 guide (implemented, not yet validated)
│   ├── 09-coverage-mutation.md    # Part 9 guide (conditional; implemented, not yet validated)
│   ├── 10-controlled-bug-discovery.md # Part 10 guide (optional, approval-gated; implemented, not yet validated)
│   └── 11-final-report.md         # Part 11 guide (implemented, not yet validated)
├── configs/                        # Reserved: reusable tool configuration templates (planned)
└── templates/
    ├── workflow-config.yaml        # Application-independent configuration template (safe defaults)
    └── workflow-state.json          # Persistent workflow state template (resumption)
```

Every stage prompt is self-contained: `START.md` loads only the current stage's prompt and guide, which keeps the workflow usable under a limited agent token budget.

## Current implementation status

| Component | Status |
|---|---|
| `START.md` | Implemented — single entry point, drives all stages from one instruction; **not yet validated in an integrated usage trial** |
| `AGENTS.md` | Implemented — persistent agent rules; **not yet validated in an integrated usage trial** |
| `WORKFLOW.md` | Implemented — stage registry, profiles, dependency/skip rules; **not yet validated in an integrated usage trial** |
| `prompts/01-discovery.md` + `guides/01-discovery.md` | Implemented — **pilot-validated end-to-end** |
| `prompts/02-static-analysis.md` + `guides/02-static-analysis.md` | Implemented — **pilot-validated end-to-end** |
| `prompts/03-local-environment.md` + `guides/03-local-environment.md` | Implemented — **pilot-validated end-to-end** |
| `prompts/04-baseline.md` + `guides/04-baseline.md` | Implemented — **pilot-validated end-to-end** |
| `prompts/05-functional-analysis.md` + `guides/05-functional-analysis.md` | Implemented — **pilot-validated end-to-end** |
| `prompts/06-test-generation.md` + `guides/06-test-generation.md` | Implemented — **pilot-validated end-to-end** |
| `prompts/07-test-execution.md` + `guides/07-test-execution.md` | Implemented — sub-parts 7.0–7.2 (revalidation, transfer, initial unchanged execution) **pilot-validated**; 7.3–7.7 (adjudication, second-engine preflight, positive control, race execution, summary) **implemented, not yet validated** |
| `prompts/08-iterative-testing.md` + `guides/08-iterative-testing.md` | Implemented — **not yet validated** |
| `prompts/09-coverage-mutation.md` + `guides/09-coverage-mutation.md` | Implemented (conditional stage) — **not yet validated** |
| `prompts/10-controlled-bug-discovery.md` + `guides/10-controlled-bug-discovery.md` | Implemented (optional research stage, approval-gated) — **not yet validated** |
| `prompts/11-final-report.md` + `guides/11-final-report.md` | Implemented — **not yet validated** |
| `templates/workflow-config.yaml` | Implemented — application-independent configuration template (safe defaults), including the `multi_agent` budget section |
| `templates/workflow-state.json` | Implemented — persistent workflow state template (resumption), including `multi_agent` delegated-task records |
| `MULTI-AGENT.md` | Implemented — native OpenCode multi-agent protocol (envelopes, permissions, budgets, installation) — **not yet validated through an integrated live trial** |
| `.opencode/agents/laravel-{orchestrator,analyst,tester,reviewer}.md` | Implemented — four native OpenCode agent definitions (V2 syntax, validated against OpenCode v2.2.5) — **not yet validated through an integrated live trial** |
| `configs/` | Reserved, currently empty |

The discovery phase, the Scenario A static analysis, functional analysis and automated test generation stages, and the Scenario B environment preparation, baseline suite execution and first-execution (7.0–7.2) stages have each been validated end-to-end on a separate Laravel pilot application (see *Pilot reference* below). The remaining runtime stages (Parts 7.3–7.11) and the entry-point layer (`START.md`, `AGENTS.md`, `WORKFLOW.md`, the templates) were completed **after** the pilot, from the pilot's preserved evidence and lessons; the native multi-agent layer (`MULTI-AGENT.md`, the four `.opencode/agents/` definitions, the `multi_agent` configuration and state sections) was added after that. All of these are implemented methodology whose first end-to-end validation is the next integrated usage trial. The stage documents remain the binding contract for those parts — but no experiment has yet confirmed how they behave in practice, and their outputs must be read with that distinction in mind.

## Tool selection principles

1. **Evidence before tools.** Discovery decides the toolchain; no tool is recommended without a measured gap it fills in this specific target.
2. **Prefer what already exists.** The target's committed dependency set, lock file, configuration and CI take priority over any external addition.
3. **No framework migration.** Extend the existing test suite and its conventions; never propose migrating test frameworks.
4. **Verify bootstrap requirements, never assume them.** For every static analysis tool, the discovery prompt requires checking whether the repository's own configuration lets it run without bootstrapping the framework (composer scripts, config paths, CI wiring) — in either direction.
5. **Derive compatibility from the complete dependency set.** PHP version compatibility comes from all requirements, the lock file, CI matrices and container images — never from the framework constraint alone.
6. **Optional tools only with measurable benefit.** A tool earns a recommendation only when discovery shows a concrete gap it closes (e.g., a coverage driver because it gates mutation testing).
7. **Record rejections.** Tools evaluated and rejected are documented with reasons, so later phases do not re-litigate decisions.
8. **Containerized fallbacks over host mutation.** When the host lacks a toolchain, container-based workarounds are preferred over installing anything on the host.
9. **Every recommendation states prerequisites, value, limitations and cost.**
10. **Security scanning is a screen, not an audit.** SAST and dependency advisories complement, never replace, human security review.

## Known limitations

- **Static phases cannot confirm runtime behavior.** Discovery and Scenario A produce *potential* findings; confirmation requires Scenario B.
- **Coverage is never claimed without measurement.** Discovery and Scenario A report only a static inventory of what has tests; measured coverage requires a running environment and a coverage driver.
- **Concurrency and transaction semantics need the real engine.** Databases differ in locking behavior; a lightweight default test engine cannot validate race conditions, so targeted second configurations are required.
- **Quality depends on evidence discipline.** Reports are only as trustworthy as their `file:line` references; human review against the guide's checklist is mandatory.
- **Agent variance.** Different agents produce different depth; the prompt's hard rules and completion criteria bound the variance but do not eliminate it.
- **Optional tools with unverified requirements stay marked *unknown*.** The workflow prefers an honest unknown over an assumption.
- **No automation scripts by design.** Orchestration is the agent's and human's job; this repository deliberately contains no Python/PHP automation.
- **Not a penetration test or compliance audit.** Security activities here are static screens within the source tree.
- **Requires source access.** Binary-only, obfuscated or hosted-without-source applications are out of scope.
- **Later runtime stages are implemented but not yet experimentally validated.** Parts 7.3–7.11 and the entry-point layer follow the same methodology as the pilot-validated parts, but no end-to-end experiment has confirmed them yet; their reports should be reviewed with correspondingly more care.
- **Multi-agent operation is implemented but not yet validated through an integrated live trial.** The native permission boundaries in the four agent definitions are scope enforcement, not security sandboxing; every enforcement gap is documented in `MULTI-AGENT.md` §3 (analyst shell read-only-ness, tester per-task path assignment, execution inside containers). Prefer the single-agent fallback whenever in doubt.

## Pilot reference

The discovery phase, the Scenario A static analysis, functional analysis and automated test generation stages, the Scenario B environment preparation, baseline suite execution and first-execution (Parts 7.0–7.2) stages were each validated end-to-end on a separate Laravel pilot application (two worktrees of the same application, at the same commit). Their reports are kept outside this repository at:

```
../formulaires-static/testing/01-discovery/          # Phase 1 — discovery
../formulaires-static/testing/02-static-analysis/    # Phase 2 — static analysis (Scenario A)
../formulaires-dynamic/testing/03-local-environment/ # Phase 3 — isolated local test environment (Scenario B)
../formulaires-dynamic/testing/04-baseline/         # Phase 4 — baseline suite execution (Scenario B)
../formulaires-static/testing/05-functional-analysis/ # Part 5 — agentic functional analysis (Scenario A)
../formulaires-static/testing/06-test-generation/    # Part 6 — automated test generation (Scenario A)
../formulaires-dynamic/testing/07-test-execution/    # Parts 7.0–7.2 — revalidation, transfer, initial unchanged execution (Scenario B)
```

Read them to understand the expected report format, evidence conventions (`file:line`, confirmed/inferred/unknown labels), raw-output preservation, the strict source-code-only vs bootstrap-dependent analysis distinction, realistic output depth, and the limitations encountered in practice (missing host toolchain with containerized fallbacks, silently narrowed scanner scopes, bootstrap-dependent analyzer configurations reclassified after review, SELinux mount failures, capability-restricted database containers, a failed attempt whose log was overwritten by its retry and had to be transcribed, a statically reasoned frontend-asset decision contradicted by the first suite run, and a PHP extension that passed every platform-requirements check yet was hard-required by a framework test helper).

The Phase 3 pilot also taught corrections that are baked into the reusable prompt and guide rather than copied verbatim: configuration isolation and network isolation are separate properties proven by separate evidence; offline runs should use `--network none` instead of trusting driver state; an ordinary bridge network must never be described as preventing external access; `--security-opt label=disable` is documented as a risk trade-off, not a free default; failed attempts and successful retries get separate raw logs; credentials stay out of reports, raw logs, commits and Docker build contexts; `RefreshDatabase` semantics are verified from the target's own wiring, never assumed; an existing `.env` is a blocker to resolve, never a file to overwrite; and the isolated configuration must be in place before the first bootstrap or lifecycle script runs.

The Phase 4 pilot taught corrections that are likewise baked into the reusable baseline prompt and guide (and into the updated Phase 3 documents) rather than copied verbatim: a static frontend-asset conclusion ("no test references built assets, therefore assets aren't needed") can only be contradicted by execution — the target's own CI pipeline is the authoritative parity signal and must be inspected before the first run; PHP extensions that framework test helpers hard-require can be mere lock-level suggestions, invisible to platform-requirements checks, so environment preparation must scan the suggestions and the target's own images and the baseline must treat their absence as a fixable environment blocker; every remediation is one recorded change plus one separate retry run with its own logs; the initial run is preserved verbatim before anything changes; failure classification precedes any fix, and only environment-class failures are fixed; stability claims are scoped to the runs actually observed (n stated); a second engine, when used, gets its own separately reported baseline; and a green suite proves only that the application matches what its own tests assert — never correctness, never coverage.

The Part 5 pilot taught corrections that are likewise baked into the reusable functional analysis prompt and guide rather than copied verbatim: prior-phase findings are re-verified rather than inherited — one carried observation was refuted and retracted, establishing that an odd-looking guard without a reachable triggering input is not a bug; gap analysis must be assertion-level, because test names promise more than their assertions deliver; doc-vs-code conflicts are registered as product decisions, never treated as noise; every bug candidate requires a recorded counter-evidence search, and functional defect candidates, latent risks, security-hardening opportunities, ambiguous product requirements and refuted candidates are classified and counted separately (candidate-inventory counts are never defect counts); every proposed test gets exactly one predetermined assertion and one of three test classes with fixed outcome-interpretation rules — normative verification, defect reproduction, characterization — because "either outcome passes" wording proves nothing; failure ordering is analyzed as a lens distinct from transactionality; a check-then-act inventory (conditional read followed by unlocked write) is a cheap systematic pass that exposes concurrency candidates invisible to "is there a transaction" checks; engine assumptions are stated per candidate, since test-engine and production-engine semantics can diverge; validation-failure response shapes are derived per client type from the target's own framework wiring and existing tests, never from generic recollection; parallel HTTP clients against a single-worker development server are disqualified as concurrency evidence — a race verification requires verified concurrent workers or independent application processes with separate database connections against a shared disposable engine, with synchronized starts, repeated interleavings and recorded reproduction counts, and an all-green nondeterministic race run never refutes a candidate; and the phase's own CSV deliverables are validated with a CSV-aware parse, which caught real row-split defects that naive comma-splitting reconciliation had hidden.

The Part 6 pilot (test generation, strategy through independent final review) taught corrections that are likewise baked into the reusable test-generation prompt and guide rather than copied verbatim: framework isolation semantics must be verified from the locked vendor tree — the suite's database-refresh trait wraps each test in a transaction (it does not re-migrate per test), which is invisible until it collides with a concurrency battery's committed-fixture requirement, and the conflict is flagged in the strategy and resolved by relocating the battery outside the wired directory scope (vendor-verified prefix-matching rule) rather than by editing shared wiring or manually committing; plan assumptions must be re-verified before code is written — the pilot's planned mechanisms repeatedly did not survive contact with source (a container mock that can never see a static Eloquent call, an in-test config flip that is inert because routes evaluate at boot, a schedule closure unreachable from a plain HTTP test, an assertion key that does not exist, an active protection the prior analysis missed), and every reconciliation is recorded while identifiers stay stable; rollback tests must capture pre-fault database state *inside* the fault double before throwing, otherwise "rolled back" and "nothing was ever written" are observationally indistinguishable and the test passes vacuously — the same vacuous-pass search also caught count-only integrity assertions (contents never proved unchanged) and tautological relationship assertions; a sequential fallback variant of a race row must be declined when it merely duplicates an existing sequential test at equal depth; a user-defined bridge network is not proven internal and a disposable database name is a safety property, never isolation proof, so the battery's preflight lists the network decision and the account's privilege set as execution-phase blockers, never probed by attempting the destructive operation; support/worker files must be placed where test discovery provably cannot load them (verified against the vendor's suffix and boot-loading rules, correcting an earlier precautionary claim); a passing defect-reproduction batch is never "green health", and dataset-expanded case counts are always kept separate from declaration counts; file-scoped test helpers are global PHP functions whose name collision fatals the suite, so generated helper names must be unique across the whole suite; and the pilot's generation was honestly recorded as baseline-informed source-only work — prior baseline execution evidence and read-only access to the installed framework source made its fixtures and prerequisites accurate, while every generated test still remained a statically reviewed, never-executed artifact.

The Parts 7.0–7.2 pilot (revalidation, transfer, initial unchanged execution) likewise taught corrections that are baked into the reusable Part 7 prompt and guide rather than copied verbatim: the baseline must be reproduced byte-identically before any generated test is transferred; transferred files are checksum-verified against the generation manifest and re-verified after execution, so "unchanged" is proven, not assumed; the first run's raw evidence is frozen before any diagnostic exists, and its failure inventory stays *preliminary* — adjudication happens afterwards, from preserved evidence, without re-running anything; a stale in-memory acting-as instance can silently bypass the intended authorization boundary (execution path not reached — a test defect, not an application verdict); a reproduced candidate can coexist with an arithmetically wrong oracle, and both facts must be recorded separately; an ambient environment variable can override a configuration default the oracle assumed (an environment finding); and a defect-reproduction failure that reveals a deeper as-built fact does not automatically refute the narrower candidate — the re-weighing is recorded. Declaration counts and expanded dataset cases stayed separate in every table, and n=2 repeatability was reported as exactly that, never as a flakiness verdict.

Do **not** copy the pilot's application-specific findings, versions, database names, credentials, paths or test counts into this repository — they belong to that application only. This repository contains the reusable process, never the findings.
