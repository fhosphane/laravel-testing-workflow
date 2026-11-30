# Discovery Prompt — Phase 1: Application and Environment Discovery

> Reusable, application-independent prompt for the discovery phase of the Laravel agentic testing workflow.
> Hand this entire file to any coding agent, together with the inputs below (or rely on the defaults).
> Expected duration: one long read-only analysis session on a repository of typical Laravel size.

## Inputs

| Input | Meaning | Default if not provided |
|---|---|---|
| `TARGET_REPOSITORY` | Path to the PHP/Laravel application to analyze | The agent's current working directory |
| `OUTPUT_DIRECTORY` | Path where the discovery reports are written | `TARGET_REPOSITORY/testing/01-discovery/` (create it if missing) |
| `RUNTIME_CONSTRAINTS` | Commands the agent may execute on the host | Read-only inspection only — see Execution rules |

## Objective

You are a coding agent performing **Phase 1 (discovery)** of a testing workflow on a PHP/Laravel application. You will statically analyze the target repository and its host toolchain, then produce **eight evidence-based discovery reports** (listed under *Expected reports*).

Discovery is the shared foundation for two later scenarios:

- **Scenario A — source code only:** analysis without bootstrapping the application (no `.env`, no migrations, no `artisan` commands, no running app, no database).
- **Scenario B — local test environment:** dynamic testing in an isolated, boottable local environment.

Your reports must determine what is feasible in each scenario **for this specific target and this specific host**, using only what you can verify.

This prompt does not assume any specific application, Laravel version, database engine, dependency set, test framework, or AI provider. Discover the facts; do not presume them.

## Execution rules (non-negotiable)

1. **Read-only on the target.** Do not modify any file in the target repository. The only location you may write to is `OUTPUT_DIRECTORY`, and only to create the eight reports.
2. **No installation, no execution of the application.** Never run `composer install/update/require`, `npm install`, `artisan` (any command), migrations, seeders, the test suite, a web server, or any part of the application. Discovery is entirely static.
3. **Host checks are allowed but limited to read-only inspection.** You may check which toolchain binaries exist and their versions (e.g., `php`, `composer`, `node`, `npm`, `docker`, database engines, static analysis binaries) and inspect files and directories. Never install anything, start or connect to any service, or send any network request to an externally configured endpoint.
4. **Never expose secrets.** Do not copy credential values from `.env` files, configuration, or CI definitions into any report. Record only that a setting exists and where it is configured. If you find real credentials committed in the repository, flag their presence as a finding **without reproducing them**.
5. **Never connect to production or any live external service.** Discovery is offline.
6. **Evidence required.** Every factual claim about the target must cite `relative/path:line` (paths relative to the target repository root). Claims of absence ("no X is used anywhere") must come from an actual repository-wide search and state how you verified them.
7. **Certainty labels.** Every non-obvious claim is either **Confirmed** (directly verified in the repository or on the host), **Inferred** (marked *inferred* — a reasoned conclusion you could not fully verify), or **Unknown** (marked *unknown* — with the reason). Never present an inference as a confirmed fact.
8. **No invention.** Report only what the code, manifests and configuration actually show. Do not invent requirements, routes, database columns, business rules, or intended behavior. If intent is unclear, describe the code as written and mark any interpretation as *inferred*.
9. **Terminology discipline.** Four distinctions must never be blurred (see *Mandatory distinctions*).
10. **Cross-report consistency.** Counts (weak spots, untested features, blockers) and cross-references must agree exactly across all eight reports.
11. **Prefer existing infrastructure.** Recommendations must extend the target's existing test infrastructure and conventions. Never propose a framework migration, and justify any new tool with a concrete, discovery-backed gap.
12. **Measurable benefit only.** Evaluate optional tools solely on benefits you can measure or argue concretely from the discovery findings. Record every tool you evaluated and rejected, with the reason.

## Mandatory distinctions

Apply these in every report where they are relevant:

1. **Declared vs locked vs installed.**
   - *Declared* = version constraints in `composer.json` (ranges like `^8.3`).
   - *Locked* = exact versions in `composer.lock` (if committed).
   - *Installed* = what is actually present in `vendor/` (checkable via `vendor/composer/installed.php` or equivalent).
   State which level every version fact comes from. If there is no lock file or no `vendor/`, say so — absence of `vendor/` means nothing is installed, even if a lock file exists.

2. **PHP compatibility comes from the complete dependency set.**
   Derive the supported PHP range from *all* available signals: `composer.json` `require` + `require-dev` + `platform` + `ext-*` requirements, the lock file's platform requirements and locked versions, CI version matrices, container base images, and version files (`.php-version`, `.tool-versions`, etc.). Where signals disagree, report all of them. **Never derive compatibility from the framework's constraint alone.**

3. **Static analysis bootstrap requirements must be verified, not assumed.**
   For every static analysis tool (PHPStan/Larastan, Psalm, linters, or whatever this repository actually uses), determine **from this repository** whether it can run without bootstrapping the framework: inspect composer scripts (e.g., `post-autoload-dump` hooks that run `artisan`), the analysis configuration (paths, level, bootstrap files), how the tool is wired as a dev dependency, and any CI job that runs it. Report the exact requirement and the supported invocation (e.g., whether `composer install --no-scripts` avoids framework bootstrap). Do **not** assume any analyzer runs bootstrap-free, and do **not** assume it needs full bootstrap — verify.

4. **Static test inventory vs measured code coverage.**
   Discovery never executes tests, so **coverage is never measured and must never be claimed, estimated, or implied**. Say "has corresponding tests" (a static mapping), never "covered", never a percentage. Every test-inventory report must state explicitly that coverage was not measured.

5. **Potential bugs vs dynamically verified bugs.**
   Statically observed issues are **potential weak spots** or **candidate bugs** — label them as such. A bug is only *verified* when reproduced at runtime, which happens in a later phase, not here.

6. **CI-asserted vs observed results.**
   You may report what CI *asserts* (e.g., "CI runs the test suite on every push, per `.github/workflows/...`"), but you must **not claim existing tests pass**. Their status is unknown until actually run.

## Procedure

Work through the following steps in order. Each step names its output report. Gaps are findings: if something expected is absent (lock file, tests, CI, migrations), report the absence with evidence.

### Step 1 — Technology inventory → `technology-inventory.md`

Discover and report, each item with evidence and with the declared/locked/installed distinction applied:

1. **PHP and framework versions** — required and locked PHP version, framework version, application name/type as declared, at all three levels available.
2. **Full dependency picture** — `composer.json` `require`/`require-dev`; is `composer.lock` committed?; is `vendor/` present?; exact locked versions of all testing-relevant packages (test framework(s), plugins, static analysis, CS fixers, mutation/coverage tooling); transitively installed but unused testing plugins (check the lock for plugin packages pulled in by the test framework).
3. **PHP compatibility range** — per the rule above, from the complete dependency set.
4. **Composer scripts** — all scripts relevant to testing/analysis, especially any that bootstrap the framework (e.g., `post-autoload-dump` running artisan commands).
5. **Database** — engines configured (default and alternates, from config and env examples), whether migrations exist, and the database settings the test environment uses (e.g., `phpunit.xml` / `.env.testing` overrides).
6. **Frontend stack** (if any) — framework, build tooling, and whether backend tests depend on built frontend assets.
7. **External services as configured** — mail, queue, cache, storage, search, third-party APIs: drivers, feature flags and configuration locations only. Never credential values.
8. **Container configuration** — Dockerfile/compose files, what they build or pull, and whether they are usable as a *test* environment (or only production-shaped).
9. **Local installation requirements** — from the application's own docs and manifests, plus the **current host toolchain status**, verified with read-only checks (which binaries exist and at which versions; which directories like `vendor/`, `node_modules/`, `.env` are present or absent).
10. **CI/CD** — what actually runs on pull requests and pushes (tests? static analysis? builds?), from the workflow files.
11. **Static analysis / lint / formatting configuration** — what config files exist, what paths and levels they cover, whether they run in CI.
12. **Runtime feature flags** — env or config flags that change application behavior (conditional routes, toggles), with their defaults in example/test environments.

### Step 2 — Application map → `application-map.md`

1. **Architecture** — application type and structure; a module/feature decomposition table with key files.
2. **Complete route inventory** — method, URI, action, middleware for every route, from the route files; note conditional routes (registered only under some flag), middleware aliases, and middleware group registration.
3. **Controllers and services, per action** — responsibilities, validation performed, authorization checks made, transactions used, side effects produced, with line references.
4. **Validation mechanisms** — where rules live (FormRequest classes vs inline `validate` calls vs dynamic/builded rules); inventory the patterns, not every rule.
5. **Authentication and authorization** — guards, providers, auth middleware, policies, gates, role checks; any conditional behavior (features disabled by configuration).
6. **Business rules as implemented** — state transitions, limits, uniqueness rules, toggles — with evidence. Report rules as the code implements them; do not add unstated intent.
7. **Major functional flows, traced end-to-end** — select the highest-value flows (typically: the primary public/user write path, the main authenticated write path, anything transactional, anything scheduled) and trace each across files: entry point → middleware → controller → service → model → response and side effects, with `file:line` at each hop.
8. **Transactions, queue, cache, mail** — exact locations of transactional writes (verified by repository-wide search), non-transactional multi-write sequences, queue/cache/mail driver usage and where side effects are synchronous or deferred.
9. **Potential weak spots** — a **numbered** list of factual, evidence-based observations that prioritize later testing: authorization breadth, race windows, non-transactional multi-writes, mass-assignment surfaces, synchronous side effects in request cycles, missing middleware, silent failure paths, and anything similar the code actually shows. Every item must be labeled a potential weak spot, not a confirmed bug. Record the final count.
10. **Unknown / not statically determinable** — what only runtime testing can answer.

### Step 3 — Database map → `database-map.md`

1. **Schema from migrations** — per table: key columns, constraints, foreign-key delete behavior, indexes, with migration file references.
2. **Models and relationships** — relations, `$fillable`/`$guarded`, casts, model event hooks, `booted()` logic.
3. **Write operations** — a table of every location where each table is written (create/update/delete), with `file:line`.
4. **Transaction inventory** — exact transaction usage found by repository-wide search (`DB::transaction`, manual `beginTransaction`), plus explicitly non-transactional multi-write sequences that could leave partial state.
5. **Concurrency-relevant constructs** — locking usage (`lockForUpdate` etc.), unique constraints that protect against races, race windows visible statically, throttle middleware and their rate limits, scheduled tasks and overlap protection.
6. **File storage** — disks used, what is stored where, authorization on file access, deletion paths.
7. **Seeders and factories** — inventory what exists and what is missing.
8. **Engine expectations vs test configuration** — which engine production config expects, which the test environment uses, and what later dynamic tests can/cannot validate on each (e.g., engine-specific locking semantics).

### Step 4 — Existing test inventory → `existing-test-inventory.md`

1. **Framework and wiring** — test framework(s) and versions (declared vs locked), wiring files (base `TestCase`, `Pest.php` or equivalent), database refresh strategy, and the full test-environment configuration (`phpunit.xml` / `.env.testing` overrides).
2. **Per-file inventory** — for every test file: what it covers, with line references; mixed styles; dead scaffolding.
3. **Mocking/faking patterns in use** — which facades/services are faked and where.
4. **CI/CD test execution** — what CI runs and does not run (explicitly note whether static analysis runs in CI, if configured).
5. **Static feature ↔ test mapping** — a table of features mapped to their tests; then a **numbered** list of features/routes/jobs with **no** corresponding tests; then minor gaps inside existing test files. Record the untested-feature count.
6. **Mandatory statement** — the report must state explicitly: this is a static inventory; coverage was **not** measured; no tests were executed; no pass/fail status is claimed for the existing suite.

### Step 5 — Scenario A feasibility → `scenario-a-feasibility.md`

Scenario A = analysis with **no application bootstrap**. Assess each applicable tool class against this repository and this host:

1. PHP syntax lint (needs only a PHP interpreter)
2. Static analysis — whatever the repository actually uses or could use (PHPStan/Larastan, Psalm, or equivalents present in the dependency set), applying the **bootstrap-verification rule**
3. SAST / security scanning (e.g., Semgrep or an equivalent available on the host or via container)
4. Dependency audit (lock-file based, e.g., `composer audit` or equivalent)
5. AI-based functional analysis (performed by you during this discovery — describe what it produced and its limits)
6. Automated test generation without bootstrap (feasible to *write*; validation requires Scenario B — say so)

For each: prerequisites; whether it requires `composer install` (and whether the repository's scripts would bootstrap the framework during install, with the supported workaround); blockers on **this host**, verified with read-only checks; container-based workaround if the host allows it; expected value; known limitations.

End with a prerequisites summary table (tool × PHP needed × composer/vendor needed × bootstrap needed × host-blocked?) and an honest bottom line separating what Scenario A can and cannot confirm.

### Step 6 — Scenario B feasibility → `scenario-b-feasibility.md`

Scenario B = running the application's real test suite (and new tests) in an **isolated local environment**. Assess:

1. **Runtime prerequisites** — PHP version and extension set derived from the complete dependency set; composer; `vendor/` from the lock; environment needed by the test suite (what `phpunit.xml`/`.env.testing` already provide vs what must be created); test database per existing test configuration; frontend build if (and only if) backend tests require it.
2. **Existing test infrastructure quality** — maturity of the current suite, fakes/factories available; state explicitly whether it should be extended (the default) with justification.
3. **Optional capability layers, each evaluated for measurable benefit only** — coverage driver (e.g., PCOV/Xdebug; note it typically gates mutation testing); mutation testing (check whether a mutation plugin is already installed transitively in the lock before recommending anything new); a second, engine-specific test database configuration for transaction/concurrency tests (state what the default test engine cannot validate); browser/end-to-end tests only if HTTP-level tests provably cannot cover a key flow.
4. **Existing container tooling** — whether the repository's docker/compose/sail-like files can serve as a test environment, or whether a plain local environment plus disposable containers is preferable (with reasoning).
5. **Requirements checklist** — a table of requirement / verified status on this host / resolution path. Also record explicitly: the existing suite's pass/fail status is unknown until it is actually run.

End with a bottom line: how close Scenario B is, what the hard blockers are, and what is optional layering.

### Step 7 — Recommended tools → `recommended-tools.md`

1. **Prioritized recommendations** for Scenario A and for Scenario B — tool, why (tied to a specific discovery finding), prerequisites, cost, limitations.
2. **Tools evaluated but NOT recommended** — with evidence-based reasons, so later phases do not re-litigate.
3. **Anti-recommendations** — traps to avoid (framework migration, unnecessary browser layers, default-database switches, anything fashionable but unmeasured here) — each justified by this target's facts, not habit.
4. **Suggested sequence** — a numbered, actionable order of operations for the next phase(s).

### Step 8 — Summary → `summary.md`

1. **Scope statement** — what this discovery did and did not do: nothing modified, installed, or executed; no coverage measured; no tests run.
2. **The application in a short paragraph** — what it is and does, from the evidence gathered.
3. **Most important findings, numbered** — with counts that match the detail reports exactly (weak-spot count, untested-feature count, blocker count).
4. **Blockers table** — blocker / impact / resolution path.
5. **Recommended tools shortlist** — consistent with `recommended-tools.md`.
6. **Next steps, numbered and actionable** — starting from resolving blockers.
7. **Deliverables table** — the eight reports and their content.

## Expected reports

Write exactly these eight files to `OUTPUT_DIRECTORY`, in Markdown:

| File | Content |
|---|---|
| `technology-inventory.md` | Versions (declared/locked/installed), dependencies, database, frontend, services, containers, CI, host toolchain status, flags |
| `application-map.md` | Modules, routes, controllers, validation, authn/authz, business rules, flows, transactions, potential weak spots, unknowns |
| `database-map.md` | Schema, relationships, write locations, transactions, concurrency constructs, file storage, seeders/factories, engine expectations |
| `existing-test-inventory.md` | Framework and wiring, per-file inventory, mocking patterns, CI facts, feature↔test mapping, untested features (static — coverage NOT measured) |
| `scenario-a-feasibility.md` | Per-tool prerequisites/blockers/workarounds without bootstrap, summary table, bottom line |
| `scenario-b-feasibility.md` | Runtime prerequisites, existing infrastructure assessment, optional layers, requirements checklist, bottom line |
| `recommended-tools.md` | Prioritized tools for both scenarios, evaluated-and-rejected list, anti-recommendations, sequence |
| `summary.md` | Scope, application overview, key findings (consistent counts), blockers, shortlist, next steps, deliverables |

## Report format conventions

- Title each report with the target application's name, as declared in the repository.
- Start each report with a line stating the conventions, e.g.: *All paths relative to the repository root. Evidence given as `file:line`. Confirmed facts unless explicitly marked **inferred** or **unknown**.*
- Prefer Markdown tables for structured facts.
- Every factual claim carries `file:line` evidence; mark *inferred* or *unknown* where applicable.

## Completion criteria and stop condition

Discovery is complete when:

1. All eight reports exist in `OUTPUT_DIRECTORY`, each with all required sections populated (or explicitly marked not-applicable with a reason).
2. Every finding is evidence-backed; certainty labels are applied; no coverage claims exist; no bug is claimed as confirmed; no pass/fail is claimed for existing tests.
3. Both feasibility reports reflect the **verified** host state, not assumptions.
4. All blockers have resolution paths; all recommendations have prerequisites and justifications.
5. All counts and cross-references are consistent across reports.

Then **STOP**. Do not implement subsequent phases: no test generation, no environment setup, no fixes, no tool installation — even if invited to continue. Discovery output must be reviewed by a human before any next phase begins.
