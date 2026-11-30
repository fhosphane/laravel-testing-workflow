# Local Environment Prompt — Phase 3: Isolated Local Test Environment (Scenario B)

> Reusable, application-independent prompt for preparing and verifying an isolated local test environment for dynamic testing (Scenario B).
> Hand this entire file to any coding agent, together with the inputs below (or rely on the defaults).
> Expected duration: one to two working sessions on a repository of typical Laravel size, provided a container runtime (or a complete host toolchain) is available.
> The phase ends **before any test is executed**: it prepares, verifies and reports readiness only.

## Inputs

| Input | Meaning | Default if not provided |
|---|---|---|
| `TARGET_REPOSITORY` | Path to the PHP/Laravel application | The agent's current working directory |
| `OUTPUT_DIRECTORY` | Path where the phase reports are written | `TARGET_REPOSITORY/testing/03-local-environment/` (create it if missing) |
| `DISCOVERY_REPORTS` | Path to this target's Phase 1 discovery reports | `TARGET_REPOSITORY/testing/01-discovery/`. If absent, derive the facts you need directly from the repository and record that discovery input was missing. |
| `RUNTIME_CONSTRAINTS` | Commands the agent may execute on the host | Container-based environment preparation with the target bind-mounted writable at a workspace path — see Execution rules |

## Objective

You are a coding agent performing **Phase 3 (local test environment)** of a testing workflow on a PHP/Laravel application. You will establish every prerequisite the *next* phase (baseline execution of the existing suite) needs, verify each one with preserved evidence, and state explicitly whether the environment is ready — without executing a single test.

The phase produces:

- an isolated PHP/Composer runtime that satisfies the target's **complete locked dependency set** at **CI parity**;
- the target's dependencies installed **from the committed lock only**, after a documented review of Composer lifecycle scripts and plugins;
- an isolated, safe test-environment configuration, with the target's **default test database preserved untouched**;
- optionally, a disposable second-engine database container for semantics the default test engine cannot validate;
- verified proof that the application bootstraps, that the existing suite is **discoverable without being executed**, and that nothing in the environment can reach — or be confused with — production or any real external service.

This prompt does not assume any specific application, Laravel version, PHP version, database engine, dependency set, test framework, host toolchain, or container runtime. Derive every version, path, engine and count fact from the target repository and, when available, the discovery reports. Do not presume them; do not copy values from any other environment's reports, including pilot reports of this workflow.

## Execution rules (non-negotiable)

1. **Write scope.** You may write only: (a) `OUTPUT_DIRECTORY` — reports, raw outputs, and a test-only configuration subdirectory (conventionally `docker/`); (b) the sanctioned runtime artifacts the workflow requires inside the repository — installed `vendor/`, the framework's cache directory, and a `.env` **only if none already exists**; (c) nothing else. Host state outside the repository is never modified.
2. **No application modification.** `composer.json`, `composer.lock`, `phpunit.xml`/test config, `app/`, `config/`, `routes/`, `database/`, `tests/`, `lang/`, `resources/`, and any production container configuration are never edited. `git diff` on tracked files must be empty at the end; `git status` may show only the sanctioned new artifacts.
3. **Never blindly overwrite an existing `.env`.** If a `.env` already exists at the repository root, do not create, overwrite, move or edit it in this phase. Record its presence as a finding and a blocker for the configuration step (Step 5) — its content belongs to the repository's owner, and an unknown `.env` may hold live credentials you must neither read into reports nor run code against. Only a repository **without** a `.env` (e.g., a fresh checkout) gets one, created from the repository's **own example template**.
4. **Isolation before bootstrap.** The isolated environment configuration must be constructed and *statically verified* before you execute anything that bootstraps the application — including `composer install`, whose lifecycle scripts may boot the framework (see Step 4/5 ordering). The first bootstrap must already run under the isolated configuration.
5. **Review lifecycle scripts and plugins before enabling them.** From `composer.json` and the lock, determine which scripts fire on `composer install` and which plugins are allow-listed, assess each for safety and necessity (Step 4), and only then run a plain install. Never reflexively pass `--no-scripts`/`--no-plugins` (that breaks CI parity and can break package discovery) — and never run scripts unreviewed. If review finds a script doing external or unsafe work, disable it with the narrowest flag, document the deviation and its cost.
6. **Lock file is law.** Install with `composer install` from the committed lock only. Never `update`, never `require`, no new packages, no framework upgrades, no new testing frameworks. The existing test framework and suite are preserved exactly as committed.
7. **Nothing is installed on the host; no sudo; no privileged containers.** If the host lacks a toolchain, use container images instead — pulled by tag, then referenced by **digest** (`name:tag@sha256:...`) for every actual run; record name, tag and digest of every image used.
8. **Runtime selection is verified, not assumed.** Before relying on any container runtime, prove it is functional **for the invoking user** with a trivial container run. If the Docker socket is inaccessible (permission denied), apply the documented troubleshooting (user `docker` group; a pre-existing shell may need a new login session or `sg docker -c '...'`), or switch to **rootless Podman** as the verbatim substitute (`docker` → `podman`). A lock-compatible host toolchain is also acceptable. Record which engine executed each command and why.
9. **Network honesty.** Every run states which network it used and why. Prefer `--network none` for runs that provably need no network (offline SQLite/bootstrap verification, test discovery — and the future default suite runs, which the next phase inherits). Use the minimum sufficient network for runs that need one (dependency installation, second-engine database access). **Never claim that an ordinary bridge network prevents external network access** — see Mandatory distinctions.
10. **SELinux/AppArmor-safe mounting.** On mandatory-labeling hosts, choose mount options from the documented ladder (see Mandatory distinctions), record the choice and its risks, and never silently mutate persistent host state (no `:Z` relabeling of the source tree).
11. **Credentials never leak.** Any credential generated in this phase is random, single-purpose, and disposable. It is stored only in env files inside the configuration subdirectory, excluded from Git by a nested `.gitignore` in that same directory, kept **outside any Docker build context** (or excluded by `.dockerignore`), never passed as Docker build args or `ENV`, never echoed into raw logs or reports, and never copied from another environment. Reports record that a credential exists and where it is stored — never its value.
12. **Every attempt gets its own raw log.** Decide the redirection path *before* each command runs; a retry never redirects to a failed attempt's path (use distinct names such as `<command>-attempt1.log` / `<command>-attempt2.log`). If a failure was overwritten before this rule could be applied, transcribe the exact observed failure output and exit code into `raw/failure-attempts.md` and note which log file holds the successful retry.
13. **Evidence and certainty labels.** Every factual claim about the target cites `relative/path:line`. Every non-obvious claim is **Confirmed** (directly verified), *inferred* (reasoned, not fully verified), or *unknown* (with the reason).
14. **No automation scripts.** Commands are executed ad hoc and recorded verbatim with their exit codes; this phase produces documents and container definitions only — no reusable orchestration, no custom framework, no tooling of its own.
15. **No test execution.** The existing suite is never run in this phase. Discovery-only mechanisms (the test framework's list-only mode) are used to prove the suite is discoverable; any full or partial run belongs to the next phase. No HTTP server is started either.

## Mandatory distinctions

Apply these in every report where they are relevant:

1. **Configuration isolation vs network isolation.** Isolating the *configuration* (test environment variables, volatile in-process drivers, an in-memory or disposable database, empty credentials) means the bootstrapped application has no addresses or credentials for production or external systems. That is a property of the application's resolved state, proven by resolved-driver evidence (e.g., `artisan about`). It says **nothing** about whether the *container* has network access — a container can be fully configured-isolated while having full outbound connectivity. The two properties are proven by separate evidence and never presented as one. A report that says "the environment is isolated" must say *which* isolation it means.

2. **Bridge networks are not offline.** An ordinary user-defined bridge network gives containers name resolution and keeps services off host ports, but its containers retain outbound access to the wider network. Never claim otherwise. Consequently:
   - Runs that need no network should use `--network none` where the engine supports it — "nothing initiated outbound traffic" then becomes a structural fact instead of an inference from driver state.
   - A database-only workload should live on an **internal** network (create it with the engine's internal option, e.g., `docker network create --internal`, which removes external routing) when the engine supports it.
   - If only a plain bridge is available, describe it accurately: "not reachable from the host, outbound still possible" — never "offline" or "no external access".

3. **SELinux mount options are a documented trade-off ladder, not a free default.** On enforcing hosts, repositories under home directories carry labels containers cannot read. The options, in order of preference for this phase:
   - `--security-opt label=disable` (per container) — no persistent host change; **risk: it disables type-enforcement confinement for that container**, so the process can read or write anything the mounted user's Unix permissions allow. Acceptable only with the mitigations this phase mandates: run as the host user (`--user`), mount only the repository, use trusted upstream images. The risk must be stated in the report, not just the flag.
   - `:Z`/`:z` on the repository mount — **forbidden here**: it persistently relabels the source tree and contaminates it for every other consumer.
   - Persistent host-side relabeling (`chcon`/`semanage fcontext`) — host-state mutation; only with explicit operator approval, never silently.
   - A disposable copy of the repository — the fallback that trades worktree fidelity for safety; record the decision if used.

4. **Failed attempts and successful retries are separate evidence.** A raw log holding a retry's output is not evidence of the failure that preceded it. Every failure must remain retrievable — in its own log file, or transcribed with its exit code into `raw/failure-attempts.md`. The failure ledger is the most reusable output of the phase; a phase with no recorded failures is a phase that erased them.

5. **RefreshDatabase semantics are verified, never assumed.** Determine from the target's own test wiring (base `TestCase`, `Pest.php` or equivalent) what the database refresh strategy actually does. The common framework trait migrates once per process and wraps each test in a rolled-back transaction — it does **not** necessarily re-run the full migration set before every test. Report the verified behavior with `file:line`. Never assert "the schema is rebuilt before every test" without proof, and record the consequence for later phases: state that transactions cannot roll back (e.g., DDL executed mid-test) must be handled by test design, not assumed away.

6. **Frontend assets: an evidenced decision, not an assumption — and static evidence alone cannot close it.** Do not conclude that frontend assets are unnecessary solely because no test explicitly references them. Grep the suite for references to built assets, then verify what the relevant assertions actually resolve (e.g., page-component assertions vs compiled bundles) — but record that this static inspection can only *suggest* assets are unneeded, never prove it: view rendering itself may invoke the asset pipeline (a layout template calling the framework's asset-manifest helper) even when every assertion targets server-side structures, and no grep can detect that. The authoritative signal is the target's own CI: if its pipeline builds frontend assets before running the test suite, the asset build is part of CI parity and belongs in this phase's environment. Where CI gives no signal, record the decision (build now, or defer), the evidence behind it, the explicit residual risk (asset-dependent failures can surface only at first suite execution), and the remediation path (build them as an environment fix in the baseline phase). Never state "tests do not need frontend assets" without the CI-parity check.

7. **Test discovery vs test execution.** Proving the suite is *discoverable* (list-only mode, count reconciled against earlier-phase inventories) is required; running any part of it is forbidden in this phase. A discovery listing with a non-zero test count and zero executed is the required end state.

8. **CI parity vs mere compatibility.** A runtime version inside the lock's allowed range is *compatible*; the version the target's own CI runs is *parity*. Prefer parity (fall back to the lock's range only if parity is unattainable, and record why). The lock file is the final arbiter of both.

9. **Ready vs presumably ready.** Readiness is an explicit statement backed by references to verification evidence — never implied by a list of completed steps, and never assumed because "everything ran".

## Procedure

Work through the steps in order. Each step names its output report. Gaps are findings: report the absence with evidence and continue with what is feasible.

### Step 1 — Environment and safety assessment → `environment.md`

Verify and record, each item with evidence:

1. **Host tool availability** — which of `php`, `composer`, `node`/`npm`, `docker`, `podman`, `git`, database clients exist on the host, at which versions. Absence of a host toolchain is a routing decision (containers), not a blocker.
2. **Container runtime functionality** — prove the engine works *for this user* (trivial container run). If Docker permission fails, apply the documented troubleshooting (user `docker` group; existing shells may need a new login or `sg docker -c '...'`) or switch to rootless Podman verbatim. Record the chosen engine and the fallback decision.
3. **Mandatory-labeling hosts** — whether the host is SELinux-Enforcing/AppArmor-enforcing, and which rung of the mount ladder (Mandatory distinction 3) every container run will use.
4. **Target repository state** — branch, commit hash, clean/dirty tree; whether `vendor/`, `.env`, `node_modules/` are present or absent; whether the working tree is a checkout, a copy, or a git worktree (worktrees affect some tooling; record it).
5. **Existing container configuration review** — inspect the repository's own Dockerfile/compose/sail-like files and decide, with evidence, whether each can serve as a *test* environment. Production-shaped images (published app images, `--no-dev` installs, web-server-only runtimes) are reviewed and rejected with reasons — never silently ignored, never modified.
6. **Existing test configuration review** — `phpunit.xml`/`.env.testing`/test wiring: what test environment the target already defines, which database the suite expects, which drivers are forced. These are reviewed and **preserved**, never modified.
7. **Chosen environment layout** — a table of layer → choice → why (runtime, composer, default test DB, optional second engine, execution style, mount strategy, network per workload class).
8. **Safety properties** — no sudo, no privileged containers, no sensitive host mounts, no production images/credentials/contact; each stated with its verification.

### Step 2 — PHP and Composer compatibility assessment → `compatibility-report.md`

Answer one question with evidence: **does the chosen runtime satisfy the complete locked dependency requirements of this target, at CI parity?**

1. **PHP range from the complete dependency set** — re-derive from the lock's require chains (all packages, dev included), the `composer.json` platform pin, the CI version matrix, and container base images. Never from the framework's constraint alone. Watch for transitive hard ceilings and floors that narrow the range below what `composer.json` suggests. Where signals disagree, report all of them.
2. **Extension requirements** — extract every `ext-*` requirement across the lock; diff against the chosen runtime's `php -m`. Every gap is either closed deliberately (an extension added to the test image with the reason) or shown to be unneeded. Also check tooling needs that are not lock requirements (e.g., archive extraction for dist installs). And check **optional-but-load-bearing extensions**: the lock's `suggest` entries may document extensions that are not mandatory Composer dependencies (so the platform-requirements check passes without them) yet are required by specific framework helpers the existing tests use — test file factories that generate binary fixtures (images, archives) are the canonical case. Scan the `suggest` sections for extensions tied to testing helpers, and cross-reference what the target's own CI and production images install beyond the lock requirements. Close any gap you find deliberately; where a gap cannot be confirmed pre-execution, record it as a known limitation with its remediation path (an environment fix in the baseline phase) rather than letting it surface silently at first suite run.
3. **Composer** — version, source image (digest-pinned), and the interpreter it executes under: composer must run under the *target's* PHP, so platform checks match the interpreter that will run the suite.
4. **Verified versions** — after installation (Step 6): framework, test framework(s), platform-reqs result, each with raw output.
5. **Image compatibility table** — every image with tag **and digest** (base, composer, database engine, locally built test image).
6. **Rejected alternatives** — every runtime option evaluated and rejected, with reasons (host install, wrong-version images, production images, unusable sail-like tooling, out-of-range PHP versions…), so later phases do not re-litigate.

### Step 3 — Test-only container environment preparation

Prepare an isolated runtime when the host toolchain is absent or not lock-compatible. All evidence feeds `setup-commands.md`; the image definition itself is a deliverable.

1. **Dockerfile template** (committed in `OUTPUT_DIRECTORY`'s configuration subdirectory, deliberately separate from any production Dockerfile):
   - base: a digest-pinned stock CLI image at the CI PHP version (fall back to the lock's range if unattainable — recorded);
   - extensions: **exactly** what the lock and the test plan require — first list the base image's stock modules (`php -m` in a throwaway run) and diff against the extracted requirements; install build deps, build the extensions, purge build deps, keep runtime libs;
   - composer: copy the binary from a digest-pinned official composer image;
   - nothing else: no application code baked in — the repository is bind-mounted at run time;
   - common stock-image gaps to check for: the extension the framework's lock most commonly requires (frequently missing from stock CLI images), archive-extraction tooling, and any engine driver the second-database plan needs.
2. **Build-context hygiene** — the build context directory must contain **only the Dockerfile**. Credential env files live in a different subdirectory, or are excluded by a `.dockerignore`; build contexts are transmitted wholesale to the engine, so no file holding a secret may ever sit in one. Never pass credentials as build args or `ENV`.
3. **Build and self-verify before touching the repository** — build with an explicit `-f` (non-default Dockerfile names fail without it), then verify the image: `php -v`, `php -m`, `composer --version`. Only after all pass does the image touch the repository.
4. **Standard run wrapper** — define once, reuse for every PHP workload:
   - `--user "$(id -u):$(id -g)"` so generated files keep host ownership (no root-owned artifacts in the tree);
   - `-e HOME=/tmp` (disposable home for composer cache inside the ephemeral container);
   - the repository bind-mounted at a fixed workspace path, `-w` set to it;
   - the SELinux mount choice from Step 1 (with its documented trade-off);
   - the network per Mandatory distinction 2: `--network none` for offline runs; the minimal sufficient network otherwise;
   - the Podman variant runs identically without any group wrapper.

### Step 4 — Composer lifecycle script and plugin review → `configuration-changes.md`

**Before** enabling any script or plugin (and before any bootstrap):

1. From `composer.json` and the lock, enumerate every script and every allow-listed plugin, and build a review table: item → does it fire on `composer install`? → what does it actually do (with `file:line`) → assessment (necessary local work / harmless / external or unsafe work) → decision.
2. Typical findings, to be **verified per target, not assumed**: the framework's post-autoload-dump hook (package discovery; local manifest writes, CI-identical, usually necessary); update-only and create-project-only scripts (non-issues for an install-only workflow); the test framework's own plugin (usually required for the existing suite to run).
3. Decide and record: plain install with everything enabled (CI-identical — the default outcome when review is clean), or the narrowest disable flag with a documented deviation and cost.
4. Anything that *would* bootstrap the application during install is what makes Step 5's ordering mandatory: the isolated configuration must exist first.

### Step 5 — Safe test environment configuration (before any bootstrap) → `configuration-changes.md`

1. **If `.env` already exists: STOP this step.** Record the pre-existing file as a finding and a blocker (Execution rule 3). Do not read its values into reports; do not run bootstrapping code against an unknown environment. Resolution is the operator's call (a fresh worktree/copy, or explicit consent to relocate the file) — never the agent's unilateral overwrite.
2. **If no `.env` exists:** create one from the repository's **own example template**, then deviate **only for isolation**, documenting every deviation (verify with a diff against the template):
   - `APP_ENV` set to the testing environment;
   - volatile stores switched to in-process drivers (session, cache, queue) so no bootstrap or artisan command writes persistent state;
   - mail left on a log driver (or equivalent no-send default);
   - everything the template ships **empty stays empty** — OAuth/SSO/API credentials, telemetry DSNs, feature tokens. The isolated environment has no secrets to leak because it was never given any.
3. **Dedicated throwaway application key** — generated in the environment (the target's own key-generate command, after dependencies exist) or by any equivalent local method; stored only in the gitignored `.env`; never reproduced in any report or log. It guards nothing real.
4. **Rely on the target's own test config.** The suite's environment is what `phpunit.xml`/`.env.testing` already defines — reviewed in Step 1 and preserved unmodified. Do not duplicate it, and create an `.env.testing` only if the target demonstrably needs one and lacks it.
5. **Statically verify the isolation configuration before the first bootstrap:** no production-looking values anywhere in the new `.env` (each risky knob enumerated with its value class — *empty*, *local-only*, *volatile*), volatile drivers set, and the Step 4 review confirming the first bootstrap will perform only local writes. Only then may Step 6 run.

### Step 6 — Dependency installation from the committed lock

1. Run `composer install --no-interaction --prefer-dist --no-progress` inside the wrapper (host or container per Step 1), with the reviewed scripts enabled per Step 4.
2. Record the exit code, package count, and raw output; note which lifecycle scripts actually fired.
3. Verify untouchedness immediately: `git diff` → empty for manifest, lock, and all application/test files; `git status` shows only sanctioned artifacts.
4. **Frontend assets:** apply Mandatory distinction 6 — an evidenced decision, never "tests don't mention them, so skip".
5. If install fails, the failure is evidence (Execution rule 12): capture it, fix the *environment* (image contents, flags), never the manifest, and re-run with a fresh log path.

### Step 7 — Databases → `database-configuration.md`

1. **Default first, default preserved.** Whatever test database the target's own config already defines is the suite's default and is **not modified**. Nothing is switched, replaced or "improved" in this step.
2. **Verify the refresh strategy's real semantics** (Mandatory distinction 5) from the target's test wiring, with `file:line`.
3. **Optional second engine** — add one **only if** the test plan needs engine-specific semantics the default cannot validate (transactions, locking, concurrency, strict modes), and record that justification. When warranted:
   - a disposable, digest-pinned database container, created empty;
   - an **internal** (or at minimum unexposed) user-defined network — no published ports; verify with the engine's port listing (empty) and the container inspect;
   - a dedicated throwaway schema plus an unprivileged user scoped to it, with credentials per Execution rule 11;
   - engine settings checked against the target's own configured expectations (charset, strict mode…), verified with actual queries, not assumed;
   - the standard capabilities of the official image respected (its entrypoint may need standard setuid/setgid capabilities to drop privileges — do not blanket-drop all capabilities; if you try and it breaks, that failure is ledger evidence);
   - the application-side connection proven end-to-end: PDO connect **and** a full migration run into the disposable schema from the PHP environment over the network.
4. **Per-invocation override mechanism, not a config edit.** Switching the suite to the second engine must happen via environment variables supplied per run (e.g., an env file passed with `--env-file`), leaving the default untouched. **Verify in the target's own config** that its test-config mechanism actually lets real environment variables override the suite's defaults (configs differ; never assume the override direction), and record the mechanism with `file:line`.
5. **Prove both paths** before declaring readiness: default-engine connectivity plus a full migration against a throwaway database (file in the container's `/tmp`, never in the repository), and second-engine connectivity if one exists.

### Step 8 — Bootstrap verification and isolation proof → `isolation-verification.md`

With the isolated configuration in place, verify — preserving every raw output:

1. **Platform fit** — `composer check-platform-reqs`, every requirement passing.
2. **Framework boot** — the framework's version command and an environment/status command that reports **resolved drivers** (the live proof of configuration isolation: environment name, database, cache/session/queue drivers, mail, telemetry state).
3. **Route health** — the framework's route listing command.
4. **Test framework availability** — the suite's runner version(s).
5. **Test discovery without execution** — the runner's list-only mode; reconcile the discovered count against earlier-phase inventories, recording agreement or discrepancy. If no list-only mode exists, find a non-executing mechanism or record a blocker — never run tests. State the count and that zero were executed.
6. **Migrations** — a full migration run against a throwaway default-engine database and (if present) the disposable second-engine schema.
7. **Network isolation facts** — which network each class of run used, the engine's port listing for every created container (empty), and the structural facts (`--network none` runs) vs driver-state inferences, kept separate per Mandatory distinction 1.
8. **Honest leak assessment** — what could still initiate outbound traffic, from where, and why it is acceptable (or a blocker) for the next phase. No environment has zero caveats; a report without any is not looking hard enough.

### Step 9 — Blockers and failure ledger → `blockers.md`

1. **Blockers for the next phase** — none, or each with impact and resolution path. An empty list must be justified, not asserted.
2. **Known limitations / accepted inconveniences** — every environmental constraint (wrapper verbosity, mount-flag requirements, ephemeral caches, untracked log files the next phase will create…), each with its workaround.
3. **Deliberate deferrals** — anything intentionally postponed (e.g., a coverage driver deferred until the phase that needs it), with the phase it belongs to.
4. **Rejected blockers** — things checked and verified **not** to be blockers, with evidence — so later phases do not re-check them.

### Step 10 — Summary → `summary.md`

1. **Explicit readiness statement** — one sentence, backed by references to Step 8 evidence: the environment **is / is not** ready for baseline test execution (Mandatory distinction 9). Never implied.
2. **What was built** — the runtime, the dependency install, the configuration, the databases — each with its evidence link.
3. **Evidence discipline note** — how failures were preserved (ledger reference), and confirmation that every claim links to a raw output.
4. **Remaining blockers for the next phase** — consistent with `blockers.md`.
5. **How to run things** — the wrapper invocation for the suite (for the *next* phase to execute), the per-invocation second-engine invocation, start/stop for any created container.
6. **Deliverables table** — every file and its content.

## Expected deliverables

Write exactly these to `OUTPUT_DIRECTORY`:

| File | Content |
|---|---|
| `environment.md` | Host/tool assessment, runtime choice and verification, mount/network strategy, git state, existing container/test-config review with verdicts, chosen layout, safety properties |
| `compatibility-report.md` | Lock-derived PHP range and extensions vs environment, composer fit, CI parity, verified versions, image digests, rejected alternatives |
| `setup-commands.md` | Every command actually executed with exit codes; the failure ledger (failure → root cause → fix); start/stop for any created container |
| `configuration-changes.md` | Full change ledger (created files, gitignore status); the lifecycle script/plugin review table; every configuration deviation documented; explicit non-changes |
| `database-configuration.md` | Preserved default test DB with verified refresh semantics; optional disposable second engine: version, digests, connection requirements, lifecycle, isolation properties |
| `isolation-verification.md` | Configuration-isolation proof per requirement, network-isolation facts, bootstrap verification table, honest leak assessment |
| `blockers.md` | Blockers for the next phase (or justified none), limitations, deferrals, rejected blockers |
| `summary.md` | Explicit readiness statement, what was built, evidence discipline, how to run things, deliverables table |
| `raw/` | Verbatim outputs of every attempt — failures and retries in **separate files** (`failure-attempts.md` transcriptions where an overwrite predates this rule) — never edited after the fact |
| `docker/` (configuration subdirectory) | The test-only image definition (committed, reproducible); credential env files (gitignored via a nested `.gitignore`, outside any build context) |

## Report format conventions

- Title each report with the target application's name, as declared in the repository.
- Start each report with a line stating the conventions, e.g.: *All paths relative to the repository root. Evidence given as `file:line`. Confirmed facts unless explicitly marked **inferred** or **unknown**.*
- Prefer Markdown tables for structured facts.
- Every version fact states its level (declared / locked / installed / CI / chosen-runtime).
- Every isolation claim states which kind of isolation it is (configuration or network) and links its evidence.
- No credential value appears anywhere; no pilot- or other-environment-specific version, database name, username, path, or test count is copied into any report.

## Completion criteria and stop condition

The phase is complete when:

1. All eight reports exist in `OUTPUT_DIRECTORY`, each with all required sections populated (or explicitly marked not-applicable with a reason), plus `raw/` and the configuration subdirectory with its deliverables.
2. The environment satisfies the complete locked dependency set at CI parity, proven by `composer check-platform-reqs` and recorded versions, with every image digest-pinned.
3. The existing suite is discoverable via a list-only mechanism with **zero tests executed**; the discovered count is reconciled against earlier-phase inventories.
4. The default test database is preserved unmodified; any second engine is disposable, unexposed, and proven end-to-end; the refresh strategy's real semantics are documented with evidence.
5. Configuration isolation is proven by resolved-driver evidence; network facts are stated accurately (`--network none` where used; no claim that a bridge blocks external access); an honest leak assessment exists.
6. Every failure has preserved evidence in its own raw file or the transcribed failure ledger; every command's exit code is recorded.
7. The repository is unmodified apart from sanctioned artifacts: `git diff` empty on tracked files, no root-owned files, credentials gitignored and outside build contexts, nothing installed on the host, no sudo, no privileged containers, no HTTP server started, no production contact.
8. `summary.md` states readiness explicitly — ready, or exactly what remains.

Then **STOP**. Do not execute the suite, do not generate tests, do not start an HTTP server, do not fix application code — even if invited to continue. Baseline execution is the next phase and requires human review of this phase's output first.
