# Static Analysis Prompt — Phase 2: Source-Code-Only Static Analysis (Scenario A)

> Reusable, application-independent prompt for the static analysis phase of the Laravel agentic testing workflow.
> Hand this entire file to any coding agent, together with the inputs below (or rely on the defaults).
> Expected duration: one working session on a repository of typical Laravel size, provided a container runtime (or a complete host toolchain) is available.

## Inputs

| Input | Meaning | Default if not provided |
|---|---|---|
| `TARGET_REPOSITORY` | Path to the PHP/Laravel application to analyze | The agent's current working directory |
| `OUTPUT_DIRECTORY` | Path where the phase reports are written | `TARGET_REPOSITORY/testing/02-static-analysis/` (create it if missing) |
| `DISCOVERY_REPORTS` | Path to this target's Phase 1 discovery reports | `TARGET_REPOSITORY/testing/01-discovery/`. If absent, derive the facts you need directly from the repository and record that discovery input was missing. |
| `RUNTIME_CONSTRAINTS` | Commands the agent may execute on the host | Container-based analysis with the target mounted read-only — see Execution rules |

## Objective

You are a coding agent performing **Phase 2 (static analysis)** of a testing workflow on a PHP/Laravel application. You will execute the target's applicable static analysis toolchain — syntax lint, SAST scanning, dependency (lock-file) audit, and type-level analysis — against the **source code only**, preserve every raw output, and classify every finding.

This phase runs under **Scenario A discipline: the application is never bootstrapped.** No `.env`, no migrations, no `artisan` commands, no HTTP server, no database, no application tests, no Composer lifecycle scripts.

The single most important classification in this phase is the distinction between:

- **Strict source-code-only analysis** — tools that read source and nothing else. These are the compliant core of this phase.
- **Bootstrap-dependent analysis** — tools or configurations that instantiate the framework's application container during analysis (e.g., Laravel-aware analyzer extensions). These are **outside strict Scenario A**. They may be executed only as clearly-labeled *supplementary* runs, and never aggregated with strict results.

This prompt does not assume any specific application, Laravel version, database engine, dependency set, or host toolchain. Derive every version, path and scope fact from the target repository and, when available, the Phase 1 discovery reports. Do not presume them.

## Execution rules (non-negotiable)

1. **Read-only on the target.** Do not modify any file in the target repository. The only location you may write to is `OUTPUT_DIRECTORY`. In every container invocation the repository is either mounted **read-only** (`:ro`) or replaced by a **disposable copy** that is itself mounted writable. Never mount the repository writable. Verify with `git status` at the end that the working tree is exactly as it was at the start.
2. **No application bootstrap.** Never run `artisan` (any command), migrations, seeders, the test suite, a web server, or any part of the application, and never execute Composer lifecycle scripts or plugins. Dependency installation (`composer install`) is permitted **only** inside a disposable temporary copy, with `--no-scripts --no-plugins`, never in the repository itself.
3. **No manifest or source modification.** `composer.json`, `composer.lock`, configuration files and application source are never edited — including to "help" a tool run. **No fixes are applied to any finding**; findings are reported, not repaired.
4. **Nothing is installed on the host.** If the host lacks a toolchain, run tools from container images instead of installing anything. Pull images by tag, then reference them by **digest** (`name:tag@sha256:...`) for every actual run; record name, tag and digest of every image used.
5. **Secrets never enter any workspace or report.** Temporary copies exclude `.env*` files, private keys, certificates, and database files. Static analysis does not need them. Never copy credential values into a report; record only that a setting exists and where it is configured.
6. **Safe temporary workspaces.** Every writable working area is created with `mktemp -d` (unique, unpredictable name) and removed by a `trap` on EXIT/INT/TERM. Never use fixed, guessable paths that concurrent runs could collide on or an attacker could pre-create.
7. **Evidence discipline.** Every factual claim about the target cites `relative/path:line`. Every run records: the commit hash, the tool version, the container image (with digest), the exit code, and the elapsed time.
8. **Certainty labels.** Every non-obvious claim is **Confirmed** (directly verified), **Inferred** (marked *inferred*), or **Unknown** (marked *unknown*, with the reason).
9. **A scan that did not run, or failed, is never a clean scan.** A zero-finding claim is only legitimate with a verified successful execution **and** a verified scan scope (files actually scanned, checked against the repository — never assumed). A tool that cannot run gets a documented blocker, never a fabricated or empty-success output.
10. **Record every rejection.** Rule sets, tool routes, and techniques evaluated and rejected are documented with the reason and evidence, so later phases do not re-litigate them.
11. **Raw output is preserved verbatim.** Every tool's output (including stderr, and including runs that revealed a methodology problem) is saved unmodified under `raw/` before any summarization happens.
12. **Stop after the reports.** No test generation, no fixes, no environment setup — even if invited to continue. The phase's output must be reviewed by a human before anything follows.

## Mandatory distinctions

Apply these in every report where they are relevant:

1. **Strict source-code-only analysis vs bootstrap-dependent analysis.**
   *Strict* tools read source files and manifests and never instantiate the framework's application container. *Bootstrap-dependent* tools or configurations resolve the application container in-process during analysis. Laravel-aware analyzer extensions (Larastan and equivalents, testbench-based extensions, any `bootstrapFiles`/artisan-dependent extension) are **officially bootstrap-dependent**: they boot the framework container to provide framework-aware reflection. A run using such a configuration is outside strict Scenario A regardless of what was or was not observable during execution — the absence of `artisan` invocations, `.env`, or a web server during a run proves nothing, because container instantiation requires none of those. Determine this **before execution** by inspecting the configuration (see the detection gate in Step 6), and label every result accordingly: *strict* or *supplementary (bootstrap-dependent, outside strict Scenario A)*. Preserve a mis-classified run's raw output and correct the claim — never silently keep a wrong classification.

2. **Tool findings vs AI-inferred candidates vs carried-over observations.**
   *Tool findings* are emitted by an executed tool and present in preserved raw output. *Inferred risks* are reasoned candidates from static code reading, never confirmed. *Carried-over observations* originate in a previous phase (e.g., Phase 1 discovery) and are **not new findings of this phase**. Every finding records its origin; the three kinds are never aggregated in any count.

3. **Findings vs execution errors.**
   For every tool, distinguish: the tool ran and found something (a *finding*); the tool ran and found nothing (a *verified clean result*); the tool failed to run (an *execution error* — invalid output, network failure, non-standard exit code). Execution errors are recorded as blockers and are **never** reported as clean results.

4. **Zero findings vs not scanned.**
   "The tool found nothing" is a claim about a completed scan. "The tool did not scan X" (excluded directory, unresolved rule set, blocked execution) is a scope limitation. Both may be true in one report; they must never be conflated.

5. **Files scanned vs files present.**
   Scan scope is verified, not assumed: the number of files a tool actually scanned is compared against the repository's own file count, and every discrepancy is explained (intentional exclusions, binaries, ignored runtime directories).

6. **Analysis scope vs repository scope.**
   A repository's own analyzer configuration (paths, level, baseline) defines what a run actually covered. Report the configuration's scope as an honest limit of the result — do not present a scoped run as a whole-repository claim.

7. **Screens, not audits.**
   SAST and dependency advisories are screens that complement, never replace, human security review. Every summary states this explicitly.

## Procedure

Work through the steps in order. Each step names its output. Gaps are findings: if something expected is absent (lock file, analyzer config, container runtime), report the absence with evidence and continue with what is feasible.

### Step 1 — Environment and dependency checks → `environment.md`

Verify and record, each item with evidence:

1. **Host tool availability** — which of `php`, `composer`, `semgrep`, `docker`, `podman`, `jq`, `git` exist on the host and at which versions. Absence of a host toolchain is a routing decision (use containers), not a blocker.
2. **Container runtime selection** — verify the runtime is *functional for this user*, not merely installed: run a trivial container (e.g., a small base image running `echo`) before relying on it. If the Docker socket is inaccessible to the current user (permission denied; non-interactive sudo unavailable), either use **rootless Podman** — CLI-compatible with `docker run` for these images; substitute `podman` verbatim — or record the blocker and the chosen fallback. If a `docker` group was configured for the user mid-session, note that an existing shell may need a new login session or `sg docker -c '...'` to activate it. Record which runtime executed each tool and why.
3. **Mandatory-labeling hosts (SELinux/AppArmor)** — on SELinux-Enforcing hosts, repository files under home directories carry labels containers cannot read, which blocks even read-only mounts. Run every container with `--security-opt label=disable` (per container, no persistent source mutation). **Never** use `:Z`, which persistently relabels the source tree.
4. **PHP version and extension derivation** — derive the supported PHP range from the *complete* dependency set: every `require.php` constraint in the lock file, the platform pin, the CI version matrix, and the production container image. Never from the framework's constraint alone. Choose analysis images whose PHP version satisfies the intersection; cross-check required `ext-*` requirements against the image's `php -m`, and if the preferred PHP image lacks a required extension, route Composer workloads to an image that has it and record the decision.
5. **Existing analysis configuration** — which analyzer config files exist, what paths and level they cover, and whether each is bootstrap-dependent (Step 6 gate). Existing SAST configuration, if any. Composer scripts that would bootstrap the framework during install (e.g., `post-autoload-dump` hooks) — recorded, never executed.
6. **Commit and tree state** — the exact commit hash analyzed, and confirmation that `vendor/`, `.env` and other runtime state are present or absent as found.

### Step 2 — Safe temporary workspace preparation (shared pattern)

Every tool that needs write access, dependency installation, or an extra configuration file works in a **disposable copy**, never in the repository:

```bash
WORK="$(mktemp -d "${TMPDIR:-/tmp}/<tool>-workspace.XXXXXXXX)"   # unique temp dir
trap 'rm -rf "$WORK"' EXIT INT TERM                               # cleanup on any exit path
mkdir -p "$WORK/src"

# Copy the repo, excluding VCS metadata, this phase's reports, and secrets:
tar --exclude=./.git --exclude=./testing \
    --exclude=./.env --exclude='./.env.*' \
    --exclude='*.key' --exclude='*.pem' --exclude='*.p12' --exclude='*.pfx' \
    --exclude='*.sqlite' --exclude='*.sqlite3' --exclude='*.db' \
    -cf - . | tar -xf - -C "$WORK/src"

# Verify the copy is faithful for the files that matter:
diff <(cd "$WORK/src" && sha256sum composer.lock | cut -d' ' -f1) \
     <(sha256sum composer.lock | cut -d' ' -f1)                   # must be identical
```

Rules baked into this pattern (each guards a real failure mode):

- Unique unpredictable paths + trap cleanup — concurrent runs never collide.
- Secrets excluded — analysis never needs them; tools and caches must never see them.
- Copy fidelity verified by hash for the lock file and any config the run depends on.
- **Do not bind-mount extra files over paths inside a read-only mount of the repository.** Container runtimes can materialize such mountpoints as real stray files in the source tree (observed with rootless Podman; a `-v ignore:/src/.ignore:ro` overlay created an untracked file in the repository). The copy-tree pattern exists to avoid this class of incident. If it ever happens anyway: delete the stray file immediately and verify with `git status`.

### Step 3 — PHP syntax lint (strict)

Run `php -l` over the application's PHP source directories (as established in the discovery reports — adjust to what actually exists in the repository):

```bash
REPO="$PWD"
PHPIMG=<php-image-resolved-in-step-1, referenced by digest>

docker run --rm --security-opt label=disable -v "$REPO":/app:ro -w /app $PHPIMG bash -c '
total=0; ok=0; failed=0
for d in <the application php source dirs>; do
  [ -d "$d" ] || continue
  for f in $(find "$d" -name "*.php" -type f | sort); do
    out=$(php -l "$f" 2>&1); rc=$?; total=$((total+1))
    echo "EXIT=$rc $f"; echo "$out"
    if [ $rc -eq 0 ]; then ok=$((ok+1)); else failed=$((failed+1)); fi
  done
done
echo "LINT-SUMMARY: total=$total ok=$ok failed=$failed"
exit $(( failed > 0 ? 1 : 0 ))' > "$OUT/raw/php-lint.txt" 2>&1
```

Requirements:

- Per-file exit codes and a total/ok/failed summary are preserved; the container's exit code reflects lint failures.
- A clean claim requires `total > 0` **and** exit 0. A non-zero container exit is reported as a failing lint, never summarized as clean.
- Record the PHP version, the image digest, the elapsed time, and the per-directory file counts. State explicitly which PHP files in the repository were **outside** the lint scope (e.g., language helpers, Blade templates, the public front controller) so the scope is complete and honest.

### Step 4 — SAST scan (strict)

Run a SAST tool available to this phase — Semgrep Community Edition via its official container image, or an equivalent present on the host or in the target's own toolchain.

**Rule set selection:**

- Probe every rule set you intend to use on a one-file dummy target first: registry sets can fail to resolve (HTTP 404) or be renamed. A set that resolves on a dummy target is safe to use on a full scan; record every set that was probed and rejected, with the reason.
- A common baseline for a Laravel target is a PHP set, a secrets-detection set, an OWASP-oriented set, plus a language pack matching the frontend stack if the discovery reports warrant one. Re-verify each set resolves at execution time.
- Disable telemetry (`--metrics off` and the corresponding env variable).

**Scope control — the silent-exclusion trap:**

SAST tools with built-in ignore defaults can silently drop common directories (notably `tests/`) from the scan without failing. You must therefore **verify what was actually scanned** and record the scope decision explicitly. If the built-in defaults do not match the intended scope, provide your own ignore file inside a **copy-tree workspace** (Step 2) — a repo-root ignore file *replaces* the built-in defaults, so list what you want excluded and keep what you want scanned unlisted. Never bind-mount the ignore file over the repository (see Step 2). Alternative ignore-file mechanisms were tested and rejected in validation (one exits with an error and scans zero files); do not re-litigate without new evidence.

**Execution and recording:**

```bash
WORK="$(mktemp -d ...)" && trap 'rm -rf "$WORK"' EXIT INT TERM    # Step 2 copy-tree
cp "$IGNORE_FILE" "$WORK/src/.semgrepignore"                      # scope decision, recorded

docker run --rm --security-opt label=disable -e SEMGREP_SEND_METRICS=off \
  -v "$WORK/src":/src:ro $SEMGREPIMG \
  semgrep scan --config <set-1> --config <set-2> ... --metrics off --json /src \
  > "$OUT/raw/semgrep.json" 2> "$OUT/raw/semgrep.stderr.txt"
```

- Save the JSON **and** stderr verbatim.
- **Scope verification (never assume):** compare `paths.scanned` from the JSON against a fresh `find` over the copy; confirm intended inclusions (e.g., test files) are present; record rules count, errors, and skipped rules.
- Optional but recommended: an independent reproducibility re-run (fresh copy-tree, same ignore file) to confirm identical file and finding counts. Preserve it as a second raw output.
- Working-directory note: if the target is a git *worktree*, the scanner may log a non-fatal warning about the `.git` pointer; verify scope was unaffected and record the note.

### Step 5 — Dependency audit (strict)

Audit the **committed lock file** — nothing is installed:

```bash
docker run --rm --security-opt label=disable -v "$PWD":/app:ro -w /app \
  -e COMPOSER_CACHE_DIR=/tmp/cache -e COMPOSER_HOME=/tmp/composer \
  $COMPOSERIMG composer audit --locked --format=json --no-interaction \
  > "$OUT/raw/composer-audit.json" 2> "$OUT/raw/composer-audit.stderr.txt"
```

- `--locked` audits exactly the committed lock file; the repository is never written, no dependencies are installed, no scripts run.
- The audit requires network access to the advisory API. If the host is offline, record an **execution blocker** — never report "no advisories".
- Distinguish three outcomes explicitly, never conflate them:
  1. **Execution error** — invalid/absent JSON, errors on stderr, or a non-standard exit code: the audit did not happen; record the blocker.
  2. **Audited, no advisories** — exit 0 and empty advisory/abandoned lists: a verified clean result.
  3. **Audited, advisories present** — the tool's advisory exit code: a *finding*, not an error.
- Record the number of locked packages the audit covered, and note the JSON shape of the Composer version used (recent releases use top-level `advisories`/`abandoned`/`filter`/`cooldown` keys rather than a nested `data.*` shape — parse what your version actually emitted).
- If no lock file is committed, the audit cannot run in locked mode: record that as a scope finding (advisories would be undeterminable), not as a clean result.

### Step 6 — Type-level analysis: bootstrap-detection gate FIRST

Before any type-level analysis, locate the repository's analyzer configuration (try the usual candidates: `phpstan.neon.dist`, `phpstan.neon`, `psalm.xml.dist`, `psalm.xml`) and apply the **detection gate**:

```bash
CONFIG=""   # first existing config file wins
for c in phpstan.neon.dist phpstan.neon psalm.xml.dist psalm.xml; do
  [ -f "$c" ] && CONFIG="$c" && break
done

if [ -n "$CONFIG" ] && grep -qiE 'larastan|orchestra/testbench|bootstrapFiles|laravel.*extension\.neon|artisan' "$CONFIG"; then
  echo "BLOCKED for strict Scenario A: $CONFIG uses a bootstrap-dependent extension."
fi
```

**If the gate hits** (the config includes a framework-aware/bootstrap-dependent extension):

- Mark the tool **DEFERRED for strict Scenario A** and do not execute that configuration as part of the strict baseline. This is not a judgment about the tool's quality — it is the strict/bootstrap distinction applied honestly.
- **Optional supplementary run:** you may still execute the repository's own config, clearly labeled *supplementary — bootstrap-dependent, outside strict Scenario A*, and keep it strictly separate from strict results in every report and count.
- **Optional strict fallback:** plain standalone PHPStan (or equivalent) **without** the framework-aware extension, run in a temp workspace, labeled *reduced type coverage, no framework-aware rules*. Record this feasibility outcome either way.

**If the gate passes** (framework-agnostic config), the run qualifies as strict:

1. Prepare the Step 2 copy-tree workspace.
2. Install dependencies **into the copy only**: `composer install --no-scripts --no-plugins --no-interaction --no-progress` via the composer image, with cache dirs pointed at the temp workspace. No lifecycle script ever runs; the manifest is never changed.
3. Run the analyzer with the repository's own config, JSON output, stderr preserved.
4. **Prove the scope:** run once more with the analyzer's debug listing (e.g., `--debug`) and count the files actually analysed; compare against `find` over the config's paths. Report the config's level and paths as the honest scope limits of the result — a scoped config never yields a whole-repository claim.
5. Record the analyzer and extension versions (from the lock file), the exit code, and elapsed time.

### Step 7 — Finding classification and deduplication → `findings.csv`

Classify every finding from this phase — and every observation carried in from discovery — in one CSV with at least these columns:

```
id,origin,tool,file,line,category,classification,severity,confidence,
description,evidence,potential_impact,false_positive_status,needs_dynamic_verification
```

**Classification taxonomy (five mutually distinct classes):**

1. **Tool findings** — emitted by an executed tool, present in preserved raw output.
2. **Security hardening recommendations** — true-positive best-practice gaps (configuration facts, statically verified) with no exploit evidence; not functional bugs.
3. **Inferred risks (unverified candidates)** — reasoned from static code reading; never confirmed; marked for dynamic verification where applicable.
4. **Product decisions** — behavior that existing tests or code assert as intended; escalate as decisions, never report as bugs.
5. **Verified functional bugs** — **impossible in this phase.** Only dynamic verification (a later phase) can produce these. Their absence here is an honest statement of scope, not a cleanliness claim.

**Origin is mandatory and separating:** every row states whether it is a *new tool finding of this phase* (with tool, version and rule) or *carried from Phase 1 discovery* (with its original location). Carried observations are never counted with new findings. Missing test coverage and undocumented requirements are never classified as bugs.

**Deduplication rules (state the decisions, don't just apply them):**

- Multiple raw hits that constitute **one logical issue** (e.g., one rule firing on every block of the same misconfiguration in one file) → **one finding**, with every hit location recorded in the evidence.
- The same rule firing across **different targets with different context or privilege levels** → **separate findings** (the impact differs).
- Overlap between tools → **merge into one finding** with all tool origins recorded.
- Raw-result counts vs unique-finding counts are reported side by side, and the reconciliation is stated.

**Cross-report count reconciliation:** re-measure any count inherited from discovery (file counts, test counts, route counts) with fresh evidence, and record agreement or discrepancy explicitly. Phase 1 artifacts are never modified to match; discrepancies are documented as discrepancies.

### Step 8 — Reports → `analysis-report.md`, `summary.md`, `commands.md`, `environment.md`

- `environment.md` — Step 1 content: host toolchain, runtime choice and why, images with digests, PHP version derivation, existing configs (with bootstrap-dependence verdicts).
- `commands.md` — every command actually executed, with exit codes and timings; anything evaluated and rejected, with evidence; the post-run verification (findings-vs-raw audit, `git status` check).
- `analysis-report.md` — per-tool results (scope, findings, errors, exit code, time), the strict vs supplementary classification of every run, count reconciliation, dedup decisions, blockers and honest gaps.
- `summary.md` — what ran and what it means: a per-tool table marking each result *strict* or *supplementary (bootstrap-dependent)*; key findings with consistent counts; the scope statement (screens-not-audits; no fixes applied; no tests executed; nothing confirmed dynamically); the backlog of inferred candidates flowing to the next phase.

## Expected deliverables

Write exactly these to `OUTPUT_DIRECTORY`:

| File | Content |
|---|---|
| `environment.md` | Host/container toolchain, runtime choice, images + digests, PHP version derivation, existing configs and their bootstrap-dependence verdicts |
| `commands.md` | Every executed command with exit codes and timings; rejections with evidence; post-run verification |
| `raw/` | Verbatim outputs of every tool run (stdout **and** stderr), plus any evidence runs (default-scope run, reproducibility re-run) — one file per run, never edited after the fact |
| `findings.csv` | Every finding, fully classified: origin, tool, `file:line`, category, class, severity, confidence, evidence, impact, false-positive status, verification need — deduplicated |
| `analysis-report.md` | Per-task results, strict vs bootstrap-dependent labeling, scope proofs, count reconciliation, dedup decisions, blockers, gaps |
| `summary.md` | The consolidated picture: per-tool table with strict/supplementary labels, key findings, scope statement, next-phase backlog |

## Report format conventions

- Title each report with the target application's name, as declared in the repository.
- Start each report with a line stating the conventions, e.g.: *All paths relative to the repository root. Evidence given as `file:line`. Confirmed facts unless explicitly marked **inferred** or **unknown**.*
- Prefer Markdown tables for structured facts; CSV for `findings.csv`.
- Every run's header facts (commit, tool version, image digest, exit code, elapsed time) accompany the result wherever it is summarized.
- The strict/supplementary label appears with **every** mention of a bootstrap-dependent run, in every file — including `summary.md`.

## Completion criteria and stop condition

The phase is complete when:

1. All six deliverables exist in `OUTPUT_DIRECTORY`, each with all required sections populated (or explicitly marked not-applicable with a reason).
2. Every applicable tool was either **executed with preserved raw output, recorded versions/digests/exit codes, and a verified scan scope** — or has a **documented blocker** with a resolution path. No tool is silently skipped.
3. Every zero-finding claim is backed by a verified successful execution and a verified scope (files scanned checked against files present).
4. Every run is labeled *strict* or *supplementary (bootstrap-dependent)*, and the two are never aggregated; any bootstrap-dependent raw output is preserved with its classification corrected.
5. `findings.csv` is complete and deduplicated; origin labels separate new tool findings from carried-over observations; no finding is claimed confirmed; no bug is claimed verified.
6. All counts are consistent across `commands.md`, `analysis-report.md`, `findings.csv` and `summary.md`, and reconcile against the raw outputs.
7. The repository is untouched: `composer.json`/`composer.lock` unmodified, no source or config changed, no stray files, `git status` clean; all temporary workspaces removed.
8. Nothing was installed on the host; no application bootstrap occurred in any strict run.

Then **STOP**. Do not fix any finding, do not generate tests, do not start Scenario B — even if invited to continue. The phase's output must be reviewed by a human before anything follows.
