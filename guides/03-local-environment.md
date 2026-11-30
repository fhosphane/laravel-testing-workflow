# Local Environment Guide — Phase 3

How to run the local environment phase (`prompts/03-local-environment.md`) on a PHP/Laravel application, review its output, and decide what comes next. Written for the human directing the work; the prompt itself is written for the agent. Everything here is application-independent: substitute your target repository and follow the same steps.

## What this phase is — and the distinctions that govern it

The agent prepares and verifies an **isolated local test environment** for dynamic testing (Scenario B) and stops **before any test is executed**: a runtime matching the target's complete locked dependency set at CI parity, dependencies installed from the committed lock, an isolated safe configuration, the default test database preserved, optionally a disposable second database engine, and verified proof that the application bootstraps and the suite is discoverable.

Four distinctions govern everything you review:

1. **Configuration isolation vs network isolation.** Empty credentials, volatile drivers and an in-memory database mean the *application* has nothing to contact — that is configuration isolation, proven by resolved-driver evidence. It says nothing about whether the *container* has network access. The reports must keep the two separate: a run on `--network none` is a structural network fact; "drivers are all array" is a configuration fact. "The environment is isolated" without saying which kind is a red flag.
2. **Bridge networks are not offline.** An ordinary user-defined bridge keeps services off host ports but leaves outbound access open. Acceptable language: "not reachable from the host". Unacceptable: "no external network access". Offline runs use `--network none`; database-only workloads prefer an internal network (`--internal`) where the engine supports it.
3. **SELinux mount options are a documented trade-off.** On enforcing hosts, the sanctioned option is `--security-opt label=disable` per container — with the risk stated (type-enforcement confinement disabled for that container, mitigated by running as the host user, mounting only the repository, and using trusted images). `:Z` on the repository is forbidden (persistent relabeling); persistent host relabeling needs your explicit approval.
4. **Failed attempts are evidence.** Every failure must remain retrievable — its own raw log, or a transcription with its exit code. The failure ledger is the most reusable artifact of the phase.

Two more distinctions you will meet in the reports: the suite's database refresh trait does **not** necessarily rebuild the full schema before every test (its real semantics must be verified from the target's own wiring, not assumed), and frontend assets must never be declared unnecessary on static evidence alone — no grep of the suite can prove it (view rendering can depend on built assets invisibly); the target's own CI pipeline is the authoritative signal, and where CI is silent the deferral, residual risk and remediation path must be recorded. A related trap: PHP extensions that framework test helpers hard-require can be mere lock-level suggestions, invisible to platform-requirements checks — the compatibility report must scan the lock's `suggest` entries and the target's own images, not just its requirements.

## Prerequisites

| Requirement | Notes |
|---|---|
| Target repository | A clean working tree (checkout, copy, or worktree) of the PHP/Laravel application at a known commit. The tree is written only with sanctioned artifacts (`vendor/`, framework cache, a `.env` only if absent). |
| A coding agent | Any agent capable of reading files and running shell and container commands. The prompt is agent-independent. |
| Discovery reports | This target's Phase 1 output (default `testing/01-discovery/`). Strongly recommended — the phase reuses the derived PHP range, test inventory and feasibility conclusions. If absent, the prompt degrades gracefully. |
| A container runtime | Docker **or** rootless Podman, functional for the invoking user — or a complete, lock-compatible host toolchain. Nothing may be installed on the host to compensate; containers are the sanctioned fallback. |
| Network access | Needed for image pulls and the dependency install. Offline bootstrap verification and test discovery run with `--network none` by design. |
| Output location | Default: `testing/03-local-environment/` inside the target repository. |
| An absent `.env` | **Check this yourself before starting.** If the working tree already contains a `.env` of unknown provenance, the configuration step becomes a blocker: the prompt forbids overwriting it, and you must decide (fresh worktree/copy, or explicit consent to relocate the file) before the agent can proceed. |

## Runtime routes: host toolchain, Docker, or rootless Podman

The prompt accepts any of three routes and requires the agent to record which one executed each command and why:

1. **Host toolchain** — acceptable if the host already has a PHP and Composer satisfying the lock's requirements. The host must not be *mutated* to reach this state.
2. **Docker** — must be proven functional for the invoking user (a trivial container run), not merely installed. Permission troubleshooting, in order: the user must be in the `docker` group; a shell that predates the group change needs a new login session or the `sg docker -c '...'` wrapper for every command. Root-owned sockets with passworded sudo close this route.
3. **Rootless Podman** — the drop-in alternative; every `docker …` invocation substitutes `podman` verbatim, with no group wrapper. Rootless operation has one known behavior: overlay-mounting files onto paths inside another mount can materialize stray files in the source tree — the prompt's patterns (bind-mount only the repository; keep credential files outside build contexts) avoid the class entirely. If a stray file ever appears: delete it and verify with `git status`.

Two runtime facts apply to every route:

- **Mandatory-labeling hosts (SELinux Enforcing):** repositories under home directories carry labels containers cannot read. The sanctioned fix is `--security-opt label=disable` per container, **with its risk documented** — it disables type-enforcement confinement for that container; the mitigations (run as the host user, mount only the repository, trusted images) are mandatory, not optional. `:Z` is forbidden — it persistently relabels the source tree. Persistent host-side relabeling (`chcon`/`semanage`) happens only with your explicit approval.
- **Images are pinned by digest.** The agent pulls by tag, then references `name:tag@sha256:...` for every actual run and records the digest — including the locally built test image's. This is what makes the environment reproducible from the committed Dockerfile.

## Credential and secret hygiene

This phase may generate throwaway credentials (a test application key; a disposable database user's password if a second engine is warranted). The rules the prompt enforces:

- generated randomly per environment, never copied from anywhere (including pilot reports of this workflow);
- stored only in env files inside the phase's configuration subdirectory, excluded from Git by a **nested `.gitignore`** in that same directory;
- kept **outside any Docker build context** (the whole context is transmitted to the engine) or excluded by a `.dockerignore`; never passed as build args or `ENV`;
- passed to containers via `--env-file`, never inline in commands whose raw logs would capture them;
- never reproduced in any report — reports record that a credential exists and where it lives.

## Invoking the prompt

1. **Fill in the inputs** (or accept the defaults):

   | Input | Example |
   |---|---|
   | `TARGET_REPOSITORY` | `/home/user/projects/my-app` (default: agent's working directory) |
   | `OUTPUT_DIRECTORY` | `/home/user/projects/my-app/testing/03-local-environment` (default) |
   | `DISCOVERY_REPORTS` | `/home/user/projects/my-app/testing/01-discovery` (default) |
   | `RUNTIME_CONSTRAINTS` | e.g., "docker is not allowed on this host; use rootless podman" if tighter than the prompt's default |

2. **Give the prompt to the agent** as a single message containing the full text of `prompts/03-local-environment.md` plus your input values — or reference the file by path if the agent can read this repository.
3. **State any tighter constraints explicitly.** If `.env` handling, mount options, or networks are constrained on your host, say so up front.
4. **Do not add application-specific instructions** ("use Postgres", "skip the MySQL container", "hardcode this PHP version"). The engine, versions and databases are derived from the target's own lock, config and CI — that derivation is the phase's core value.
5. **Watch the boundaries.** During the phase the agent must not: execute any test, start an HTTP server, modify any tracked file, overwrite an existing `.env`, install anything on the host, use sudo or privileged containers, pass `composer update`, or let credentials into reports, logs, commits or build contexts. If it proposes any of these, remind it of the execution rules — or stop it.
6. **Expect one to two sessions' work.** Every step either completes with preserved evidence or produces a documented blocker; there are no silent skips.

## Expected outputs

Eight reports plus raw evidence and the configuration subdirectory, in `OUTPUT_DIRECTORY`:

| File | Answers |
|---|---|
| `environment.md` | What toolchain exists, which runtime was chosen and proven functional, how mounts and networks are handled, whether the repo's own container config can serve testing (usually not — with reasons), the chosen layout and its safety properties |
| `compatibility-report.md` | Does the runtime satisfy the complete locked dependency set at CI parity — lock-derived PHP range and extensions, composer fit, verified versions, image digests, rejected alternatives |
| `setup-commands.md` | Exactly what was executed with exit codes; the failure ledger (failure → root cause → fix); how to start/stop any created container |
| `configuration-changes.md` | Everything created or changed, with gitignore status; the lifecycle script/plugin review table; every configuration deviation documented; the explicit non-changes |
| `database-configuration.md` | The preserved default test DB (with the *verified* refresh semantics), and the optional disposable second engine: version, digest, connection requirements, lifecycle, isolation properties |
| `isolation-verification.md` | Configuration-isolation proof per requirement, network facts per run class, the bootstrap verification table, and the honest leak assessment |
| `blockers.md` | Blockers for the next phase (or a justified none), limitations and deferrals with resolution paths, and verified non-blockers |
| `summary.md` | The explicit readiness statement, what was built, evidence discipline, how to run things, deliverables table |
| `raw/` | Verbatim outputs of every attempt — **failures and retries in separate files** — the immutable foundation every claim traces back to |
| `docker/` | The test-only image definition (committed) and credential env files (gitignored, outside the build context) |

## Reviewing the outputs

Do not declare the phase complete unreviewed. Work through this checklist:

1. **Run the claims-vs-raw audit.** Pick every readiness-relevant claim (or a solid sample) and check it against the preserved raw output: the exit code, the version string, the empty port listing. Any claim that does not trace to raw output is disqualifying.
2. **Verify the readiness statement is explicit.** `summary.md` must say, in one sentence backed by evidence references, that the environment **is** (or is not) ready for baseline test execution. Readiness implied by a list of completed steps is not readiness.
3. **Check the isolation language.** Every isolation claim must say which kind it is. Configuration isolation must be proven by resolved-driver evidence (the environment/status command output), not by listing `.env` values. Network claims must be accurate: `--network none` where nothing needed network; "no external access" attributed to a plain bridge network is a critical error.
4. **Check the order of operations.** The isolated `.env` must have been constructed and statically verified **before** the first bootstrap — including the `composer install` whose lifecycle scripts boot the framework. And the lifecycle script/plugin review must precede the install, as a completed table, not a post-hoc note. If the reports show bootstrap before isolation, the phase must be re-verified, not reworded.
5. **Check the `.env` provenance.** The test `.env` must be created from the repository's own example template, with every deviation documented and nothing copied from outside. If a `.env` pre-existed the phase, the reports must show it was treated as a blocker — never overwritten.
6. **Verify the default database is preserved.** The target's own test configuration (`phpunit.xml`/`.env.testing`) must be unmodified, and the reports must document the refresh strategy's **verified** semantics. "RefreshDatabase rebuilds the schema before every test" without `file:line` proof is a red flag.
7. **Check the second engine's justification and exposure.** A second database must exist only because the test plan needs engine-specific semantics; it must be digest-pinned, disposable, on an internal or unexposed network, with a dedicated unprivileged user, proven end-to-end (PDO connect **and** full migrations), and selectable per-invocation via environment variables — with the override mechanism verified against the target's own config.
8. **Check test discovery without execution.** The suite's runner must have been exercised only in list-only mode; the discovered count reconciled against the earlier-phase inventory; zero tests executed stated explicitly.
9. **Check the frontend-asset decision.** It must cite what the relevant assertions actually resolve **and what the target's own CI does before its test job** — an asset build in CI's test pipeline means the suite is expected to run with built assets, and the environment should build them too. "No test mentions assets" is insufficient even alongside the assertion analysis: static inspection cannot prove assets unneeded, only a suite run can. Where the decision is to defer, the residual risk (asset-dependent failures at first suite execution) and the remediation path (an environment fix in the baseline phase) must be recorded.
10. **Check the failure ledger.** Every failure must be retrievable — its own raw file, or a transcription with its exit code in `raw/failure-attempts.md`. A phase reporting zero failures after visible retries means evidence was overwritten: ask for the transcription.
11. **Scan for secrets.** No credential value anywhere — including raw logs of database verification commands (those must use the env file, not inline passwords) and including any file inside the Docker build context.
12. **Verify untouchedness yourself.** Run `git status` and `git diff`: no tracked file modified, no root-owned files, only sanctioned new artifacts. Confirm the credential files are ignored (`git check-ignore`).
13. **Check digests and reproducibility.** Every image recorded with tag and digest; the Dockerfile committed in the phase's configuration directory; the environment rebuildable from the committed definition.

If you find issues, ask the agent to correct the specific reports — keeping the same format conventions — rather than re-running the phase from scratch. Exceptions that need correction everywhere they appear: mislabeled isolation claims and an ordering violation (bootstrap before isolation).

## Common execution failures and solutions

All of the following were observed in validation of this workflow; the reusable solutions are verified, not theoretical.

| Symptom | Cause | Solution |
|---|---|---|
| `docker: permission denied while trying to connect to the Docker API` | Socket is root-owned; user not in the `docker` group; sudo passworded | Configure the group (a pre-existing shell needs a new login session or `sg docker -c '...'` per command) — or switch to **rootless Podman**, identical commands with `podman`. Record the choice. |
| `composer install` fails: archive extraction impossible | Stock PHP CLI images ship neither the zip extension nor an unzip binary | Add extraction tooling to the test image, rebuild, re-run; keep the failure in the ledger. |
| First suite run (baseline phase) errors on a missing PHP extension although the platform-requirements check passed | The extension is a `suggest` entry, not a requirement — optional for the application, but hard-required by a framework test helper (e.g., a binary-file-generating test factory) | Scan the lock's `suggest` sections and the target's own CI/production images during environment preparation, and close the gap deliberately. If it still surfaces at first suite execution, the baseline phase fixes it as an environment change: add the extension to the test-tooling image, rebuild from the committed Dockerfile, record the change and its retry. |
| `docker build` fails: "failed to read dockerfile" | The Dockerfile has a non-default name and the build omitted `-f` | Always build with an explicit `-f <path>`. |
| Database container exits immediately: `setgid: Operation not permitted` | A blanket `--cap-drop=ALL` blocked the official image's entrypoint, which needs standard capabilities to drop to its unprivileged user | Remove the blanket drop; keep `--security-opt no-new-privileges:true` and the unexposed network. Ledger the failure. |
| Container cannot read the repository: "Could not open input file: artisan" (or equivalent) | SELinux-Enforcing host + a mount missing the label option | Add the chosen mount option (sanctioned: `--security-opt label=disable`, risk documented) to **every** run wrapper; ledger the failure. |
| A one-off PHP probe fails oddly in CLI context | Shell-vs-PHP environment differences (e.g., expecting an `$ENV` superglobal that CLI PHP does not provide) | Use PHP's own `getenv()`/`$_ENV` correctly in probes; ledger the mistake. |
| A failed attempt's log is gone, only the retry's output remains | The retry redirected to the same path as the failed attempt | Transcribe the exact observed failure output and exit code into `raw/failure-attempts.md`; note which file holds the retry. Every subsequent attempt gets its own path *before* it runs. |
| Test-config environment variables don't override the suite's DB | The target's test config forces its own values, or the override direction differs from what was assumed | Verify the override mechanism against the target's actual test config before relying on it; if values are forced, record a blocker with the narrowest sanctioned workaround — never edit the test config. |
| Untracked log/cache files appear in the tree after bootstrap runs | The framework writes runtime logs the repository's gitignore doesn't cover | Expected and cosmetic; note it in `blockers.md` with cleanup guidance. Do not edit the repository's `.gitignore` to "fix" it. |
| No list-only mode in the suite's runner | The test framework genuinely lacks one | Find a non-executing discovery mechanism or record a blocker — never "just run the suite quickly". |

## Completion criteria

The phase is complete when:

- [ ] All eight reports exist, each with its required sections populated (or explicitly marked not-applicable, with a reason)
- [ ] The runtime satisfies the complete locked dependency set at CI parity, proven by `composer check-platform-reqs` and recorded versions; every image digest-pinned; extensions that are only lock-level suggestions but required by test helpers are checked and closed, or recorded as limitations with their remediation path
- [ ] The suite is discoverable with **zero tests executed**, the count reconciled against earlier-phase inventories
- [ ] The default test database is preserved unmodified; any second engine is disposable, unexposed, proven end-to-end, and opt-in per invocation; refresh semantics verified with `file:line`
- [ ] Configuration isolation is proven by resolved-driver evidence; network facts are stated accurately; an honest leak assessment exists
- [ ] The isolated configuration was in place — and statically verified — before any bootstrap; lifecycle scripts and plugins were reviewed before the install
- [ ] Every failure is retrievable (own raw file or transcribed ledger); every command's exit code is recorded
- [ ] No credential value appears in any report, raw log, commit, or build context; credential files are gitignored
- [ ] The repository is unmodified apart from sanctioned artifacts; nothing installed on the host; no sudo; no privileged containers; no HTTP server; no production contact
- [ ] `summary.md` states readiness explicitly, backed by evidence references

## Common mistakes

1. **Running the suite "just to check the environment".** The phase's entire value is a verified, evidence-backed environment handed to a *deliberate* baseline run. One quick execution destroys the discipline (and the baseline).
2. **Presenting configuration isolation as network isolation.** Empty credentials prove the app has nothing to contact; they prove nothing about the container's connectivity. Keep the evidence kinds separate.
3. **Claiming a bridge network blocks external access.** It does not. Use `--network none` for offline runs and internal networks for database workloads — and describe plain bridges accurately.
4. **Overwriting an existing `.env`.** Unknown content, possibly live credentials. It is a blocker for the operator to resolve, never a file for the agent to replace.
5. **Bootstrapping before the isolated configuration exists.** The first lifecycle script can boot the framework; the isolated `.env` must precede the first `composer install`.
6. **Assuming RefreshDatabase rebuilds the schema per test.** Verify from the target's wiring; record the verified behavior and its consequences.
7. **Skipping frontend assets "because tests don't mention them".** No grep can prove assets are unneeded — layout rendering can invoke the asset pipeline even when no assertion touches a bundle. Check the target's own CI first (an asset build before the test job means build them here); otherwise record the deferral with its residual risk and remediation path.
8. **Blindly passing `--no-scripts`/`--no-plugins`, or running scripts unreviewed.** Both are failures: the first breaks CI parity and can break package discovery; the second runs unreviewed code. The review table comes first; the default outcome is a plain, CI-identical install.
9. **Letting a retry overwrite a failure's log.** Distinct paths per attempt, decided before the command runs; transcribe anything already lost.
10. **Credentials in commands, build contexts, or reports.** Random, gitignored, outside the context, via `--env-file`, values never reproduced.
11. **Hardcoding values from another environment** — a version, database name, username, path, or test count copied from a pilot or previous target. Every value is derived from *this* target's lock, config and CI.
12. **Improving the repository along the way.** Editing `phpunit.xml`, "fixing" the gitignore, tidying configs — all out of scope. The tree changes only through sanctioned artifacts.

## After this phase

- Review the reports against the checklist above, then decide: proceed to **baseline suite execution** (`prompts/04-baseline.md` — the next phase runs the existing suite as-is to establish a real baseline, never assumed green), or resolve blockers first.
- Keep the reports and raw evidence with the target: the next phase's prompt consumes the wrapper invocations, the connection requirements and the failure ledger as its inputs.
- The environment stays valid until the target's lock file, CI version, test configuration, or the host's container engine change materially. Re-run the phase (with fresh image digests — tags move, digests don't) rather than patching old reports by hand.
- Do not start the next phase from this guide — each subsequent phase has its own prompt and guide (see the repository README for implementation status).
