# Static Analysis Guide — Phase 2

How to run the static analysis phase (`prompts/02-static-analysis.md`) on a PHP/Laravel application, review its output, and decide what comes next. Written for the human directing the work; the prompt itself is written for the agent. Everything here is application-independent: substitute your target repository and follow the same steps.

## What this phase is — and the distinction that governs it

The agent executes the target's applicable static analysis toolchain against **source code only**: a PHP syntax lint, a SAST scan, a lock-file dependency audit, and — where the repository's own configuration permits — type-level analysis. The application is never bootstrapped: no `.env`, no migrations, no `artisan`, no web server, no database, no tests.

The one distinction you must keep in view while reviewing everything: **strict source-code-only analysis vs bootstrap-dependent analysis.**

- **Strict** tools read source and manifests and never instantiate the framework's application container. Lint, SAST and lock-file audit are strict by nature. Type-level analysis is strict *only if* the repository's analyzer configuration is framework-agnostic.
- **Bootstrap-dependent** tools or configurations resolve the application container during analysis. Laravel-aware analyzer extensions (Larastan and similar) officially boot the Laravel application container to provide framework-aware reflection — so **any run using a Larastan-based configuration is bootstrap-dependent and sits outside the strict phase**, no matter how uneventful the run looked. The absence of `artisan`, `.env` or a web server during a run proves nothing: container instantiation requires none of them.

A bootstrap-dependent run is not worthless — it may be executed and kept as **supplementary evidence**, clearly labeled and never counted with strict results. What is never acceptable is presenting it as strict. The prompt enforces this with a detection gate *before* any type-level analysis; your job as reviewer is to verify the labeling.

## Prerequisites

| Requirement | Notes |
|---|---|
| Target repository | A clean working tree (checkout or local copy) of the PHP/Laravel application. Read access is sufficient; the repository is never written. |
| A coding agent | Any agent capable of reading files and running read-only and containerized shell commands. The prompt is agent-independent. |
| Discovery reports | This target's Phase 1 output (default `testing/01-discovery/`). Strongly recommended — the phase reuses the discovered PHP range, source layout and toolchain facts. If absent, the prompt degrades gracefully and derives facts directly. |
| A container runtime | Docker **or** rootless Podman, functional for the invoking user. A complete host toolchain (PHP, Composer, Semgrep) also works. **Nothing may be installed on the host to compensate for a missing tool — containers are the sanctioned fallback.** |
| Network access | Needed for image pulls and the dependency-audit advisory API. If offline, the audit becomes a documented blocker — never a "no vulnerabilities" claim. |
| Output location | Default: `testing/02-static-analysis/` inside the target repository. |

## Runtime routes: host toolchain, Docker, or rootless Podman

The prompt accepts any of three routes and requires the agent to record which one executed each tool and why:

1. **Host toolchain** — fine if the host already has a suitable PHP, Composer and SAST binary. The host must not be *mutated* to reach this state (no package installs to "help" the phase along).
2. **Docker** — verify it is functional **for the invoking user**, not merely installed: a `docker info` permission error (root-owned socket, passworded sudo) means the route is closed for now. Remedy on the host side is adding the user to the `docker` group — but a shell session that predates the change needs a new login or `sg docker -c '...'` to activate it. Containerized analysis otherwise behaves identically.
3. **Rootless Podman** — the drop-in alternative when Docker is inaccessible; the prompt's `docker run` templates work verbatim with `podman`. Rootless operation has one behavior worth knowing: bind-mounting a file **over a path inside another bind mount** (e.g., an ignore file on top of a read-only repository mount) can materialize that mountpoint as a real stray file in the source tree. The prompt's copy-tree pattern avoids this entirely — writable work happens in disposable copies, never overlays on the repository. If a stray file ever appears: delete it and confirm the tree is clean with `git status`.

Two runtime facts that apply to every route:

- **Mandatory-labeling hosts (SELinux Enforcing):** repository files under home directories carry labels containers cannot read, which blocks even read-only mounts. The prescribed fix is `--security-opt label=disable` per container. `:Z` is forbidden — it persistently relabels the source tree.
- **Images are pinned by digest.** The agent pulls by tag, then references `name:tag@sha256:...` for every actual run and records the digest in `environment.md`. This makes each run traceable and reproducible.

## Safe temporary workspace preparation

Two of the tools (SAST with a custom ignore file; type-level analysis, which needs dependencies installed) require write access somewhere. The repository is never that place. The prompt prescribes one pattern for all of it:

1. `mktemp -d` creates a unique, unpredictable workspace; a `trap` removes it on every exit path (normal, interrupt, error). Fixed paths under `/tmp` are forbidden — they invite collisions and pre-planting.
2. The repository is copied into the workspace with `tar`, excluding VCS metadata, the phase's own reports, and **all secret material** (`.env*`, keys, certificates, database files). Static analysis never needs secrets; they must never sit where tools and caches can read or log them.
3. Copy fidelity is verified by hash for the files the run depends on (the lock file, the analyzer config).

This pattern is also the answer to the stray-file problem above: an ignore file needed by a scanner goes **inside the copy**, never mounted over the repository.

## Invoking the prompt

1. **Fill in the inputs** (or accept the defaults):

   | Input | Example |
   |---|---|
   | `TARGET_REPOSITORY` | `/home/user/projects/my-app` (default: agent's working directory) |
   | `OUTPUT_DIRECTORY` | `/home/user/projects/my-app/testing/02-static-analysis` (default) |
   | `DISCOVERY_REPORTS` | `/home/user/projects/my-app/testing/01-discovery` (default) |
   | `RUNTIME_CONSTRAINTS` | e.g., "docker is not allowed on this host; use rootless podman" if tighter than the prompt's default |

2. **Give the prompt to the agent** as a single message containing the full text of `prompts/02-static-analysis.md` plus your input values — or reference the file by path if the agent can read this repository.
3. **State any tighter constraints explicitly.** If your host forbids container runtimes or network access, say so up front; the prompt will route around it or record blockers.
4. **Do not add application-specific instructions** ("focus on the admin module", "skip the vendor-adjacent code"). Uniform execution is what makes reports comparable across targets and over time.
5. **Watch the boundaries.** During the phase the agent must not: write anywhere in the repository except `OUTPUT_DIRECTORY`, mount the repository writable, run `artisan`/migrations/tests/a web server, execute Composer lifecycle scripts, install anything on the host, or apply fixes to findings. If it proposes any of these, remind it of the execution rules — or stop it.
6. **Expect session-length work**, roughly proportional to repository size. Every tool either runs with preserved evidence or produces a documented blocker; there are no silent skips.

## Expected outputs

Six deliverables in `OUTPUT_DIRECTORY`:

| File | Answers |
|---|---|
| `environment.md` | What toolchain exists (host and container), which runtime executed what and why, which images and digests, which PHP version — derived from the full dependency set, not the framework constraint |
| `commands.md` | Exactly what was executed, with exit codes and timings; what was tried and rejected; the post-run verification steps |
| `raw/` | Verbatim tool outputs (stdout and stderr), including evidence runs — the immutable foundation every claim must trace back to |
| `findings.csv` | Every finding, classified and deduplicated, with origin (new tool finding vs carried from discovery), evidence, impact and verification need |
| `analysis-report.md` | Per-tool results with scope proofs, the strict vs bootstrap-dependent labeling, count reconciliation, dedup decisions, blockers and honest gaps |
| `summary.md` | The consolidated picture: what ran, what it found, what it means, what flows to the next phase |

## Reviewing the outputs

Do not forward the reports to the next phase unreviewed. Work through this checklist:

1. **Run the findings-vs-raw audit.** Pick every reported finding (or a solid sample on a large report) and check it against the preserved raw output: the file, the line, the rule. Any claim that does not trace to raw output is disqualifying — ask for a correction.
2. **Verify every zero-finding claim.** For each "no findings" result, confirm three things exist in the evidence: a successful exit code, a recorded scan scope, and a scope check (files scanned vs files present). A clean claim without all three is not a clean claim.
3. **Check the strict/bootstrap labeling.** Find every type-level analysis result and confirm it carries a label: *strict* (config passed the detection gate) or *supplementary — bootstrap-dependent* (gate hit; run optional and separated). If a Larastan-based run is presented as strict, that report must be corrected before anything else — the raw output may stand, the classification may not.
4. **Check the lint guardrail.** The lint summary must show a non-zero total and exit 0 for a clean result; a non-zero container exit must be reported as failures found.
5. **Check the audit outcome trichotomy.** `composer audit` results must be one of: *execution error* (invalid JSON, stderr errors, non-standard exit — a blocker, never clean), *audited clean* (exit 0, empty advisory lists), or *audited with advisories* (a finding). "The audit failed, so there are no vulnerabilities" anywhere in the reports is a critical error.
6. **Check scan-scope honesty.** The SAST section should state what was scanned and what was excluded — and should have caught any silent default exclusions (test directories are the classic case). The file count scanned must be reconciled against the repository's actual files, with discrepancies explained.
7. **Check origin separation in `findings.csv`.** New tool findings and observations carried from discovery must be distinguishable in every count. "The phase found N issues" mixing both is wrong.
8. **Check the classification discipline.** No finding may be labeled a confirmed or verified bug — dynamic verification is a later phase. Behavior asserted as intended by existing tests should appear as a *product decision*, not a defect. Missing test coverage must not appear as a bug at all.
9. **Check versions and scope recording.** Every run's summary carries the commit hash, tool version, image digest, exit code and elapsed time; a scoped analyzer config (its paths and level) is reported as the honest limit of its result, not generalized to the repository.
10. **Verify the repository is untouched.** Run `git status` yourself: no modified manifests, no source changes, no stray files, no leftover workspaces. Also confirm `composer.json`/`composer.lock` show no diffs.
11. **Check that rejections are recorded.** Rule sets that failed to resolve, routes that were blocked, techniques that misbehaved — each documented with evidence, so the next run doesn't rediscover them the hard way.
12. **Confirm the screens-not-audits statement.** `summary.md` must say, in substance: SAST and dependency advisories are screens, not audits; nothing was dynamically verified; no fixes were applied.

If you find issues, ask the agent to correct the specific reports — keeping the same format conventions — rather than re-running the phase from scratch. One exception: a mis-classified bootstrap-dependent run needs its classification corrected everywhere it appears, in every file.

## Common execution failures and solutions

| Symptom | Cause | Solution |
|---|---|---|
| `docker: permission denied while trying to connect to the Docker API` | Docker socket is root-owned; user not in `docker` group; sudo passworded | Either configure the group (new login session or `sg docker -c '...'` in the existing session) or switch to **rootless Podman** — identical commands, substitute `podman`. Record the choice either way. |
| Read-only mount fails: `Permission denied` reading repository files | SELinux-Enforcing + home-directory file labels | `--security-opt label=disable` on every container. **Never `:Z`** — it relabels the source tree persistently. |
| SAST scanned fewer files than the repository has, with no error | Scanner's built-in ignore defaults silently excluded directories (commonly `tests/`) | Provide a custom ignore file inside a **copy-tree workspace** (a repo-root ignore file replaces the defaults), re-scan, verify `paths.scanned` against a `find`, and record the scope decision. |
| An untracked stray file appears in the repository after a scan | Bind-mounting a file over a path inside a read-only bind mount (rootless Podman materializes the mountpoint) | Delete the stray file immediately, verify with `git status`, and use the copy-tree pattern instead of overlay mounts. |
| Alternative ignore-file mechanism fails (exit error, zero files scanned) | Not supported by that scanner version/mount combination | Recorded as rejected with evidence — use the copy-tree pattern; don't re-litigate without new evidence. |
| A registry rule set returns HTTP 404 | The set does not exist (or was renamed) at scan time | Probe every rule set on a one-file dummy target **before** the full scan; record rejections. Never let a failed set silently shrink a scan. |
| Chosen PHP image lacks an extension the dependency set requires | Stock CLI images ship minimal extension sets | Check the image's `php -m` against the lock's `ext-*` requirements in Step 1; route workloads to an image that satisfies them (a Composer image is a common carrier) and record the decision. |
| `composer audit` produces no valid JSON / errors on stderr / a non-standard exit | Network failure, API unreachable, version mismatch | This is an **execution error**, not a clean result. Record it as a blocker with the stderr preserved; never summarize as "no advisories". |
| `composer audit` exits non-zero with valid JSON listing advisories | Advisories were found | Correct behavior: record them as **findings** (with package, version, advisory identifier), not as errors. |
| The analyzer config includes a framework-aware extension (e.g., Larastan) | The extension boots the framework container during analysis | Detection gate should have caught it: mark the tool **DEFERRED** for the strict phase; optionally run it as a labeled *supplementary (bootstrap-dependent)* result; optionally run plain analyzer without the extension, labeled *reduced coverage*. |
| Lint container exits non-zero | Syntax errors exist (that is the tool working) | Report it as a failing lint with the per-file failures — never as a clean result. |
| Scanner logs a "not a git repository" warning on a worktree checkout | `.git` is a pointer file outside the read-only mount | Harmless if scope is verified unaffected — confirm the file counts and note it. |
| Any tool "fails" but the report claims zero findings | Conflation of failure with cleanliness | Disqualifying. The report must distinguish execution errors from verified-clean results everywhere. |

## Completion criteria

The phase is complete when:

- [ ] All six deliverables exist, each with its required sections populated (or explicitly marked not-applicable, with a reason)
- [ ] Every applicable tool was executed with preserved raw output, or has a documented blocker with a resolution path — no silent skips
- [ ] Every zero-finding claim is backed by a verified successful execution and a verified scan scope
- [ ] Every run is labeled *strict* or *supplementary (bootstrap-dependent)*, consistently, across all files — and the two are never aggregated
- [ ] `findings.csv` is classified under the five-class taxonomy, deduplicated, with origins separating new tool findings from carried-over observations
- [ ] No finding is claimed confirmed; no bug is claimed verified; no pass/fail status is claimed for anything executed dynamically (nothing was)
- [ ] All counts are consistent across reports and reconcile against the raw outputs; discrepancies vs discovery are documented, not patched
- [ ] Versions, image digests, exit codes, elapsed times and the commit hash are recorded for every run
- [ ] Nothing outside `OUTPUT_DIRECTORY` was modified: no manifest or source changes, no host installs, no application bootstrap, `git status` clean, temp workspaces removed
- [ ] No fixes were applied to any finding, and no tests were generated

## Common mistakes

1. **Installing a host toolchain to make the phase "easier".** The sanctioned fallback is containers. A mutated host invalidates the environment record and can contaminate later phases.
2. **Accepting "0 findings" without evidence.** Zero is only meaningful next to a successful exit code, a recorded scope, and a scope check. Failure and cleanliness look identical in a careless summary.
3. **Treating a bootstrap-dependent run as strict.** The run may be kept as supplementary evidence; the classification may not be bent. This is the phase's most consequential labeling decision.
4. **Aggregating carried-over discovery observations with new tool findings.** Different origins, different confidence, different obligations — the counts must stay separate.
5. **Mounting the repository writable, or overlaying files onto it.** All writable work belongs in disposable, secret-free, `mktemp` workspaces. Stray-file incidents come from forgetting this.
6. **Letting secrets into a workspace or report.** `.env` files, keys, certificates and database files are excluded at copy time; credential *values* never appear in reports.
7. **Letting the agent fix what it found.** Findings flow to a human decision (and to dynamic verification where applicable). A fix applied during analysis is a scope violation and muddies every subsequent count.
8. **Deleting or "tidying" raw outputs after summarizing.** The raw files are the phase's immutable evidence, including the runs that exposed methodology problems — they stay.
9. **Skipping the final `git status` check.** The phase's read-only claim is verified, not assumed. Check it yourself during review.
10. **Continuing straight into test generation or fixes.** The prompt's stop condition is deliberate: human review of this phase's output comes first; Scenario A's remaining activities and Scenario B each get their own prompt and review.

## After this phase

- **Security hardening recommendations** go to the repository owners as review input — they are configuration facts, verified statically, but prioritizing and applying them is a human decision outside this workflow's scope.
- **Inferred risks and unverified candidates** become the dynamic-verification backlog for the scenario that can run the application; nothing is confirmed until then.
- **Supplementary (bootstrap-dependent) results** remain labeled and quarantined in every artifact they touch; if the target later wants bootstrap-aware analysis as a first-class activity, that is a deliberate, separately-documented decision — not a relabeling of this phase's output.
- The phase's reports stay valid until the target's dependencies, configuration or structure change materially. Re-run the phase (with fresh image digests — tags move, digests don't) rather than patching old findings by hand.
- Do not start the next phase from this guide — each subsequent phase has its own prompt and guide (see the repository README for implementation status).
