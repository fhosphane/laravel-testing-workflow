# Laravel Agentic Testing Workflow

A reusable, application-independent testing workflow for PHP/Laravel applications, built entirely from existing static analysis, automated testing and agentic AI tooling.

## Project objective

This repository is a collection of reusable prompts, guides, configurations and report templates that let any capable coding agent test a PHP/Laravel application using the application's **own** existing toolchain — static analyzers, security scanners, test frameworks, coverage and mutation tooling.

It is **not** a custom testing framework. Nothing here is installed as a dependency, imported by application code, or executed as automation scripts. The deliverables are documents: a prompt tells an agent what to discover and how to report it; a guide tells a human how to run, review and act on the results.

Everything is written to be:

- **Application-independent** — no prompt, guide or template assumes a specific application, Laravel version, database engine, or dependency set. Discovery determines those facts per target.
- **Agent-independent** — prompts are self-contained instructions with explicit inputs and defaults, usable by any coding agent that can read files and run read-only shell commands.

## Testing scenarios

The workflow defines two testing scenarios. Both start from the **same discovery process** and share **the same generated test artifacts**: tests written under Scenario A are executed and refined under Scenario B.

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
| 2 | Scenario A | Source code only, no bootstrap | **Static analysis stage implemented** — `prompts/02-static-analysis.md`, `guides/02-static-analysis.md`; functional analysis and test generation outlined only |
| 3 | Scenario B | Isolated local test environment | Outlined only — prompt/guide planned |

Outline of the full lifecycle:

1. **Discovery (Phase 1).** A coding agent statically analyzes the target repository and its host toolchain, and produces eight discovery reports with `file:line` evidence. Nothing is installed, executed or modified.
2. **Scenario A (Phase 2).** Static analysis, security scanning and AI-based functional analysis run against source only, using tools verified during discovery to work without bootstrap. The **static analysis stage is implemented**: syntax lint, SAST scanning, lock-file dependency audit and type-level analysis execute with every raw output preserved and every finding classified; a detection gate separates framework-agnostic analyzer configurations (strict) from bootstrap-dependent ones (kept as labeled supplementary evidence). Candidate tests are generated in a later stage following the target's own conventions. All findings remain *potential*.
3. **Scenario B (Phase 3).** An isolated environment is provisioned per the feasibility report. The existing suite is run to establish a real baseline (never assumed green), generated tests are executed and refined, potential bugs are confirmed or refuted dynamically, and coverage/mutation tooling validates that tests assert real behavior.
4. **Iteration.** Findings from either scenario feed back into the backlog; Scenario A candidates that need runtime confirmation flow into Scenario B.

The static analysis stage of Scenario A is implemented and has been validated end-to-end on the pilot application (see *Pilot reference* below). The remaining Scenario A activities (AI-based functional analysis, test generation) and Scenario B are intentionally **not implemented yet** — see status below.

## Repository structure

```
laravel-testing-workflow/
├── README.md                       # This file
├── prompts/
│   ├── 01-discovery.md            # Phase 1 discovery prompt (implemented)
│   ├── 02-static-analysis.md       # Phase 2 static analysis prompt (implemented)
│   ├── 02-functional-analysis.md   # Planned: Scenario A functional analysis + test generation prompt
│   └── 03-scenario-b.md           # Planned: Scenario B prompt
├── guides/
│   ├── 01-discovery.md             # Phase 1 guide (implemented)
│   ├── 02-static-analysis.md       # Phase 2 guide (implemented)
│   ├── 02-functional-analysis.md   # Planned: Scenario A functional analysis + test generation guide
│   └── 03-scenario-b.md           # Planned: Scenario B guide
├── configs/                        # Reserved: reusable tool configuration templates (planned)
└── templates/                     # Reserved: report templates for later phases (planned)
```

## Current implementation status

| Component | Status |
|---|---|
| `prompts/01-discovery.md` | Implemented — reusable discovery prompt |
| `guides/01-discovery.md` | Implemented — how to run, review and complete discovery |
| `prompts/02-static-analysis.md` | Implemented — reusable Scenario A static analysis prompt |
| `guides/02-static-analysis.md` | Implemented — how to run, review and complete static analysis |
| Scenario A functional analysis + test generation prompt and guide | Not implemented (planned) |
| Scenario B prompt + guide | Not implemented (planned) |
| `configs/` | Reserved, currently empty |
| `templates/` | Reserved, currently empty |

The discovery phase and the Scenario A static analysis stage have each been validated end-to-end on a separate Laravel pilot application (see *Pilot reference* below). Subsequent phases will only be implemented after the preceding phase's pilot output has been reviewed and the lessons incorporated.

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

## Pilot reference

The discovery phase and the Scenario A static analysis stage were each validated end-to-end on a separate Laravel pilot application. Its reports are kept outside this repository at:

```
../formulaires-static/testing/01-discovery/          # Phase 1 — discovery
../formulaires-static/testing/02-static-analysis/    # Phase 2 — static analysis (Scenario A)
```

Read them to understand the expected report format, evidence conventions (`file:line`, confirmed/inferred/unknown labels), raw-output preservation, the strict source-code-only vs bootstrap-dependent analysis distinction, realistic output depth, and the limitations encountered in practice (missing host toolchain with containerized fallbacks, silently narrowed scanner scopes, bootstrap-dependent analyzer configurations reclassified after review).

Do **not** copy the pilot's application-specific findings into this repository — they belong to that application only. This repository contains the reusable process, never the findings.
