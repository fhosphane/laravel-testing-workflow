# MULTI-AGENT.md — Native OpenCode Multi-Agent Operation

> Multi-agent operation of the Laravel agentic testing workflow using OpenCode's native agents: `.opencode/agents/laravel-orchestrator.md`, `laravel-analyst.md`, `laravel-tester.md` and `laravel-reviewer.md`. The workflow stays driven by **one starting instruction**; delegation is an execution detail governed by this document. Single-agent operation (`START.md` alone) remains the always-available fallback.
>
> **Validation status: smoke-tested successfully** — native multi-agent delegation, concurrent child sessions, and the task budget and return protocol (record in §11; no timestamps or metrics). **Not yet validated:** adversarial permission enforcement (no bypass attempt has been run against the permission rules) and the full integrated Laravel testing workflow (no complete live multi-agent run of Parts 1–11). The pilot-validated parts remain Parts 1–6 and 7.0–7.2; the multi-agent layer inherits that same honesty rule.

## 1. Compatibility

- Requires OpenCode **v2.x** (validated against v2.2.5; `opencode --version`).
- Uses the V2 agent format: Markdown files with frontmatter (`description`, `mode`, `permissions` as an ordered rule list, optional `color`/`steps`), discovered from `.opencode/agents/` (project) or `~/.config/opencode/agents/` (global).
- V1 differences (for reference only; do not use V1 fields): V1 used `permission`/`bash`/`task` and top-level `tools`/`disable`/`maxSteps`/`prompt` — all deprecated in V2. The files here are V2-only.
- Subagents always run in background child sessions with fresh context; the parent receives a report when a child goes idle. A subagent uses its own configured permissions, never a subset of its parent's. Subagents with no `model` field inherit the parent session's model — no provider/model IDs are hardcoded.
- Reference: <https://opencode.ai/v2/docs/agents>, <https://opencode.ai/v2/docs/permissions>.

## 2. Agent roster

| Agent ID | Mode | Writes | Shell | Role |
|---|---|---|---|---|
| `laravel-orchestrator` | primary | `testing/**` only (state, config record, reports, evidence) — sensitive environment files (`**/.env*`, including nested) stay approval-gated even inside `testing/`; every other edit path approval-gated | approval-gated by default (read-only probes allowed; commits/pushes denied); Code Mode (`execute`) approval-gated — never required by any stage | Entry point: reads `START.md`/`AGENTS.md`/`WORKFLOW.md`, owns state, plans the budget, delegates, holds approvals, verifies deliverables, produces the final report. The only agent that may launch the three subagents. |
| `laravel-analyst` | subagent | none | read-only probes only (explicit default-ask; write-capable commands denied) | Discovery, static analysis, business-logic tracing, bug candidates, independent requirement/oracle identification, risk-based test planning (Parts 1, 2, 5). |
| `laravel-tester` | subagent | assigned generated test files + task-owned evidence dirs only | test execution allowed; container runtime commands (`docker exec` / `docker compose exec` / `docker run` / `docker compose run`) individually approved (ask) against the envelope's isolation proof; provisioning/lifecycle/migrations/direct database CLI clients (`mysql`/`mysqldump`/`psql`/`sqlite3`)/commits denied | Baseline, test generation, execution, test-implementation corrections, regression, optional coverage/mutation (Parts 4, 6–9). |
| `laravel-reviewer` | subagent | none | none | Independent quality review, oracle verification, vacuous-assertion hunt, fixture/isolation review, counter-evidence, adjudication support, final-claim verification (all Parts, read-only). |

## 3. Permission boundaries and their honest limits

Native rules implement the boundaries as far as OpenCode supports; the table records every limit explicitly. **Prompt-level restrictions are procedural controls, never security sandboxing** — no report may claim otherwise.

| Requirement | Native enforcement | Documented limitation |
|---|---|---|
| Only the orchestrator delegates to workflow subagents | `subagent` deny-all then allow the three `laravel-*` IDs on the orchestrator (last match wins) | Other primary agents (e.g. `build`) still have their default permissions and could launch subagents. Optional project hardening: repeat the orchestrator's `subagent` rules under `agents.build` in the target's `opencode.jsonc`. |
| No recursive delegation | `subagent: * → deny` on all three subagents | — |
| Reviewer: no edits, no shell | `edit`, `shell`, `subagent`, `execute` all denied | Web fetch/search and read/glob/grep remain available (intended). |
| Analyst source access read-only | `edit` denied; write-capable/destructive shell commands denied; **explicit `shell: * → ask` default** so unmatched commands prompt; read-only probes allowed | The native base policy ALLOWS unmatched commands — the explicit default-ask rule exists precisely because the base policy cannot be relied on. Shell matching is still best-effort scanner work; a novel write-capable command falls to the default `ask`, not a deny. Not sandboxing. |
| Tester edits restricted to assigned paths | **Deny-by-default (`edit: * → deny`), then narrow allows (`tests/**`, `testing/**`), then explicit protections ordered LAST so they override the allows:** `testing/workflow-state.json`, `testing/workflow-config.yaml`, `phpunit.xml*`, and the shared test wiring/base classes (`tests/TestCase.php`, `tests/CreatesApplication.php`, `tests/DuskTestCase.php`) | The **per-task** assignment (which test files/evidence dirs) is envelope-level, not native; original and generated test files share the `tests/` tree and cannot be separated by path rules. Non-standard test or output directories need project-local rule additions. Execution inside a container runs with the container's own filesystem view — host edit rules do not apply there; the envelope's scope statement governs. |
| Shell cannot bypass edit restrictions | Destructive/write-capable commands denied (analyst, tester); **explicit `shell: * → ask` defaults on analyst and tester** (the orchestrator already had one) so nothing unmatched runs silently | Scanner analysis is best-effort; commands the scanner cannot analyze fail closed only when a deny rule applies. Un-enumerable write paths (e.g. `cp` for the tester) stay at `ask` rather than being claimed blocked. |
| Shell reads cannot bypass sensitive-file read restrictions | Broad file-reading allows (`cat`/`head`/`tail`/`wc`/`file`/`grep`/`rg`) and Git-history commands (`git show`, `git diff`, `git log` — where the agent allows them) are each followed by **ordered `*.env*` ask guards**, mirroring the native read base policy's `*.env`/`*.env.*` ask | The guards are prefix matches on the scanner's command string — best-effort. Unusual readers (`xxd`, `od`, `strings`, …) are not broadly allowed and fall to the default `ask`; a user's persisted "allow always" approval can widen any of this. Not sandboxing. |
| Sensitive environment files protected against edits at any depth | Orchestrator: `edit .env` / `.env.*` / `**/.env*` all `ask`, ordered last; tester: `edit **/.env*` deny, ordered after its `tests/**`/`testing/**` allows; analyst and reviewer: all edits denied | Without the `**/.env*` rules, a nested `.env` inside an allowed tree (e.g. `testing/.env`) would be writable under the broad allows; root-level `.env*` is covered by the orchestrator's explicit rules and, on the tester, by deny-by-default. Path matching is the native matcher's behavior, which this layer cannot verify; a non-standard layout needs project-local rule additions. Not sandboxing. |
| Sensitive-file reads via the read tool | Native read base policy asks for `*.env` / `*.env.*` | Whether a **nested** `.env` path (e.g. `testing/.env`) matches the base policy is native matcher behavior this layer cannot strengthen or verify; the envelope's allowed-read scope and the `AGENTS.md` credential rules remain the procedural control. |
| Git-history exposure of sensitive files | `git show *.env*` ask (orchestrator, analyst); `git diff *.env*` / `git log *.env*` ask (orchestrator, analyst, tester) — all ordered after the broad git allows | The guards are prefix matches on the command string — best-effort. History-exposing forms the scanner cannot parse (pathspec variants, `git archive`/`git export`) fall to the agent's default (`ask` on analyst/tester, default-ask on the orchestrator); a persisted "allow always" approval can widen any of this. Not sandboxing. |
| No unconditional container runtime execution | Tester: `docker exec *`, `docker compose exec *`, `docker run *`, `docker compose run *` are `ask` — **each command individually approved**, valid only inside the envelope's verified isolated execution environment; lifecycle commands remain denied. Orchestrator: the default-ask covers everything not explicitly allowed | Native rules cannot verify the isolation proof; the envelope's isolation evidence and the `AGENTS.md` gates remain binding. Approved ephemeral test-container execution is thereby possible without authorizing arbitrary container lifecycle management. A persisted "allow always" approval can widen a pattern — review saved approvals. |
| Strict analysis separated from bootstrap-dependent execution | Analyst: `vendor/bin/larastan *` denied; `vendor/bin/phpstan *`/`vendor/bin/psalm *` allowed for **strict, source-only runs only** | Native rules cannot inspect configuration contents: whether a phpstan run is strict or bootstrap-dependent depends on the target's analyzer configuration. The pre-execution verification (the Part 2 detection gate applied to `phpstan.neon` / `phpstan.neon.dist` / the composer extension list) is a procedural envelope-level control, not native enforcement. A bootstrap-dependent run is never executed by the analyst; the orchestrator may run it as approval-gated supplementary evidence, strictly separated from strict results. |
| No automatic commits/pushes | `git commit *` and `git push *` denied on all four agents | Other write paths remain `ask`/procedural. |
| No production credentials or production DB access; no destructive DB ops without verified isolation | `.env` reads ask (base policy) and the shell `*.env*` guards keep shell reads at `ask`; direct database CLI clients (`mysql`/`mysqldump`/`psql`/`sqlite3`) denied (analyst, tester); DB/container lifecycle denied (tester, analyst) or asked (orchestrator); `AGENTS.md` gates apply unchanged — including the requirement to verify the expected disposable server identity independently of the connection configuration before any destructive database operation | Native rules cannot know which database is "production" — the resolved-connection isolation proof, the independent server-identity verification and the approval gates remain the binding safety mechanism. Denying direct CLI clients closes the shell path that would bypass the isolation proof; framework-level database access through test execution remains governed by the envelope's isolation evidence. |
| Central state is orchestrator-only | Tester: `edit testing/workflow-state.json` and `testing/workflow-config.yaml` denied **after** the `testing/**` allow (last match wins); analyst and reviewer have no edits at all; the orchestrator's own edit rules allow only `testing/**` | Other agents are not restricted — optional project hardening as above. |
| Code Mode (`execute`) denied unless separately authorized | `execute: * → deny` on all three subagents; `execute: * → ask` on the orchestrator | No workflow stage or prompt requires Code Mode; every orchestrator use needs a separate, explicit per-use approval. There is no native conditional allow — "separately authorized" means per-use approval or a deliberate project-local rule change. A persisted "allow always" approval can widen it — review saved approvals. |

Approval prompts (`ask`) raised inside background subagent sessions surface to the client; non-interactive clients must handle them. A subagent blocked on an unresolved approval must be treated by the orchestrator as not-yet-returned (see §8).

## 4. Task delegation protocol

Every delegated task is one `subagent` tool launch carrying **one task envelope**. The envelope is the subagent's only context beyond its own system prompt — subagents never read the whole workflow and never repeat unrelated discovery.

Mandatory envelope fields:

1. **Task ID** — stable, recorded in the state (e.g. `T-05-analyst-functional`).
2. **Target application path** (absolute).
3. **Workflow repository path** (absolute).
4. **Current stage** (`WORKFLOW.md` stage ID) and, when relevant, the operational phase (§6).
5. **Exact objective** — one bounded outcome, not "do the stage".
6. **Required input artifacts** — specific paths from `artifact_references`, with checkpoint summaries where they exist.
7. **Relevant prompt and guide paths** — exactly the current stage's `prompts/NN-*.md` and `guides/NN-*.md`, plus `AGENTS.md`. Never later stages' documents.
8. **Allowed read and write scope** — the explicit path list; for the tester, the exact assigned test files and task-owned evidence directory.
9. **Expected deliverables** — named artifacts with expected machine-readable shape (CSV/report/log paths).
10. **Quality gates** — copied from the stage's registry entry, scoped to this task.
11. **Execution limits** — batch size, iteration ceiling, wall-time guidance, `steps` budget if the project sets one.
12. **Stop conditions** — blockers that must stop the task immediately (approval needed, isolation proof absent, budget hit, twice-failing correction).

Mandatory return contract (the subagent's final report):

- **Task ID.**
- **Completion status** — `completed` | `partial` | `blocked`.
- **Concise summary.**
- **Artifact references** — where every deliverable was (or must be) persisted.
- **Evidence references** — `file:line` for every finding; raw-log paths for every run.
- **Uncertainties.**
- **Remaining blockers.**

**Text returns vs persisted artifacts.** The analyst and the reviewer never write files: their deliverables are read-only **text returns**. The orchestrator persists each returned report at the artifact path the return names, records the persistence in the state, and the **persisted copy — not the session text — is the artifact of record**. Only the tester writes deliverables directly to disk, inside its assigned write scope (generated test files and task-owned evidence directories).

Orchestrator duties around every task: verify deliverables against the gates itself (files exist, machine-readable results parse, counts reconcile, write scope respected, evidence preserved); a successful subagent response is never accepted as proof; a failed or partial task is retried once with a corrected envelope, then recorded as blocked; never let a verification failure silently pass a quality gate.

## 5. Parallel execution rules

Native mechanism: the `subagent` tool launches background child sessions; independent launches run concurrently (bounded by `multi_agent.max_parallel_subagents`).

Parallelizable when independent: source-analysis scopes (analyst), read-only reviews (reviewer), disjoint test-generation batches (tester), oracle investigations (analyst/reviewer).

Never parallelized — always serialized through the orchestrator:

- Environment preparation, migrations, container/database lifecycle, and every write to the central workflow state.
- Destructive operations on any shared database (and never by independent agents).
- Concurrent writes to the same file.

Stage dependencies are unchanged from `WORKFLOW.md`: the **baseline must be established before generated-test execution**; a **test-generation task requires a completed relevant scenario backlog** (functional-analysis outputs); the orchestrator waits for required subagent outputs before advancing dependent tasks. If safe parallel execution is unavailable (capability missing, budget of one), delegate sequentially — the protocol is identical.

## 6. Operational phases

Ordinary testing organizes the `WORKFLOW.md` registry into five phases. The registry remains the binding contract; Parts 1–11 stay reusable technical instructions, and no pilot-specific sub-stage or artifact is forced onto ordinary testing. Research mode additionally retains the detailed experimental methodology (including approval-gated controlled bug discovery).

| Phase | Stage IDs (`WORKFLOW.md`) | Lead | Notes |
|---|---|---|---|
| 1 — Discovery | `discovery` | Orchestrator (analyst supports discovery) | Read-only; no environment work yet. |
| 2 — Analysis, Planning and Environment | `static-analysis`; `environment-verification` (runtime/research); `functional-analysis` | Analyst (`environment-verification` is orchestrator-held and serialized) | Registry order binds: `environment-verification` follows `static-analysis` and is never parallelized with it. Safety approvals and environment preparation are serialized and orchestrator-held. Independent reviewer oracle verification may run in parallel within budget. |
| 3 — Test Generation and Review | `baseline`; `test-generation` + independent review | Tester generates (disjoint batches); reviewer reviews | Baseline and generation are independent of each other; both precede Phase 4. Review scope per budget tier. |
| 4 — Execution and Refinement | `test-execution`; `iterative-testing`; `coverage-mutation` (conditional) | Tester executes; reviewer counter-evidence/adjudication support | Research profile may extend with approval-gated `controlled-bug-discovery`. |
| 5 — Final Reporting | `final-report` | Orchestrator | Reviewer verifies final claims (count recomputation) before the orchestrator writes the report. |

## 7. Budget management

Configured under `multi_agent` in `templates/workflow-config.yaml`. These are **operational planning limits, not guaranteed provider token limits**. Never launch an agent merely because it exists. When the budget is exhausted: preserve completed work, checkpoint the state, and report partial results honestly — and when `multi_agent.fallback_to_single_agent` is `true` (the default), the orchestrator continues the remaining stages itself under the same documents, recording the fallback in the state.

**One effective budget.** Iteration and scenario limits are resolved once, at configuration resolution (`START.md` Step 2), into a single effective budget recorded in the state: when `multi_agent.enabled` is `true`, the `multi_agent` values are authoritative for scenarios, generated cases and correction iterations, and the effective correction budget is the **stricter** of `limits.max_iterations` and `multi_agent.max_correction_iterations`; in single-agent mode (or after a fallback) the `limits` block governs. Two conflicting ceilings are never silently averaged, ignored, or both applied at different times — the resolved values and their source are recorded.

**Two distinct exhaustions.** *Delegation-budget exhaustion* (`max_delegated_tasks` / `max_parallel_subagents` reached) only switches execution mode: the single-agent fallback (or re-planning within the remaining tasks) continues the work inside the **same overall budget** — everything delegated work already consumed counts. *Overall workflow-budget exhaustion* (scenario/case ceilings, correction iterations, time ceilings) stops the workflow at the `WORKFLOW.md` stopping conditions; neither delegation nor a mode switch may exceed or reset it.

| Tier (default: standard; compact remains available) | `max_parallel_subagents` | `max_delegated_tasks` | Scenarios / cases | Correction iterations | Independent review scope | Expensive conditional stages |
|---|---|---|---|---|---|---|
| `compact` | 1 | 6 | ~20 prioritized scenarios / ~30 generated cases | 1 | Critical findings + highest-risk tests | disabled (`conditional_stages.* = false`) |
| `standard` (default) | 2 | 12 | ~30 prioritized scenarios / ~45 generated cases | up to 2 | Prioritized generated tests | per `conditional_stages` |
| `research` | 2 | configurable (suggested 20) | broad, configured | configured | Prioritized tests + methodology review | per `conditional_stages`; `controlled_bug_discovery` remains **approval-gated** (`conditional_stages` flag **and** a recorded user approval) |

## 8. State and resumption

The state template (`templates/workflow-state.json`) records, under `multi_agent`: `enabled`, `budget_profile`, `delegated_tasks[]` (each with `task_id`, `assigned_agent`, `status`, `session_reference`, `input_fingerprint`, `artifact_references`, `unresolved_findings`, `return_summary`), `remaining_delegation_budget`, and `effective_budget` (the single effective budget resolved at configuration load per §7 — its scenario/case/correction values and their source). Task status vocabulary: `pending` | `in-flight` | `returned` | `verified` | `rejected` | `blocked` | `cancelled`.

Rules:

- **Only the orchestrator writes the central state**, including every delegated-task record.
- On resumption, **never assume an interrupted child session is still running or completed**. Reconcile first: treat every `in-flight` task as unknown; check whether its deliverables and raw evidence exist on disk; only then mark it `verified`, `rejected` (re-delegate once with a corrected envelope) or `blocked`.
- **A potentially active task must never conflict with its retry.** Before re-delegating any task whose prior child session may still be active, establish that the old session is no longer writing: confirm the child session is idle or terminated (its `session_reference`, the client's session list, or the deliverables' stability on disk). If that cannot be established, either have the client terminate the session or route the corrected envelope to **disjoint paths** — never re-delegate into the same assigned write scope while the prior session's status is unknown. Record the decision either way. Two sessions never share one assigned write scope.
- Resume from incomplete tasks without overwriting or re-running anything whose prior evidence exists — the same evidence-preservation rules as `START.md` resumption apply per task.
- `session_reference` records the OpenCode child session ID when the parent has it; it is a convenience, never proof of completion.

## 9. Portable installation

OpenCode discovers `.opencode/` directories **from the current directory up to the filesystem root**. When OpenCode is launched inside the target application, a workflow repository that is a *sibling* (or anywhere outside the target's ancestor chain) is **not** discovered — the four agent files must be installed once, by choice, in one of two ways. Nothing is installed automatically; existing agent definitions are never overwritten (the `laravel-*` IDs avoid collisions).

**Option A — project-local (recommended).** From the workflow repository, run once per target:

```sh
mkdir -p /path/to/target-app/.opencode/agents
cp .opencode/agents/laravel-orchestrator.md  /path/to/target-app/.opencode/agents/
cp .opencode/agents/laravel-analyst.md       /path/to/target-app/.opencode/agents/
cp .opencode/agents/laravel-tester.md       /path/to/target-app/.opencode/agents/
cp .opencode/agents/laravel-reviewer.md    /path/to/target-app/.opencode/agents/
```

Or, to keep a single source of truth, symlink instead of copying:

```sh
mkdir -p /path/to/target-app/.opencode/agents
for a in orchestrator analyst tester reviewer; do
  ln -s /path/to/laravel-testing-workflow/.opencode/agents/laravel-$a.md \
        /path/to/target-app/.opencode/agents/laravel-$a.md
done
```

**Option B — global (one-time, affects every project).** Makes the four agents discoverable everywhere:

```sh
mkdir -p ~/.config/opencode/agents
cp .opencode/agents/laravel-*.md ~/.config/opencode/agents/
```

Check first that no existing `laravel-orchestrator.md`, `laravel-analyst.md`, `laravel-tester.md` or `laravel-reviewer.md` is present at the destination; if one is, do not overwrite it.

**Reload:** configuration changes are picked up without a restart (OpenCode watches agent files); use `/reload` in the client to force an immediate reload. No service restart is needed.

**Making the orchestrator the session's agent** (choose one):

- Interactive: select `laravel-orchestrator` in your client's agent list (or set `"default_agent": "laravel-orchestrator"` in the target's `opencode.json(c)` — add the field, never overwrite an existing config).
- Non-interactive one-liner: `opencode run --agent laravel-orchestrator "<the initiation message below>"`.

## 10. The single initiation prompt (multi-agent mode)

After installation (§9), start OpenCode in the target application's directory, select the `laravel-orchestrator` agent, and give it this one message (edit only the repository path):

```
Read /path/to/laravel-testing-workflow/START.md, AGENTS.md, WORKFLOW.md and MULTI-AGENT.md and run the workflow they define on this repository — the current working directory is the target application. Follow their steps exactly and obey AGENTS.md throughout, wherever the workflow repository happens to live. Use the workflow configuration if one exists, otherwise safe defaults recorded for my review. Delegate bounded tasks to the laravel-analyst, laravel-tester and laravel-reviewer subagents per MULTI-AGENT.md within the configured multi-agent budget, verify their deliverables yourself, and fall back to single-agent operation if delegation is unavailable or the budget is exhausted. Continue automatically between stages within the boundaries the workflow defines, stop for approval whenever the workflow requires it, and produce the final report when the workflow finishes or reaches a blocking condition.
```

No other user prompt is needed per stage; the user answers approval prompts and reviews checkpoints. If `multi_agent.enabled` is `false` in the configuration, the orchestrator runs the identical workflow single-agent. `AGENTS.md`, the approval gates and the evidence rules apply unchanged in both modes and to every delegated task.

## 11. Known limitations of this layer

- **Smoke-tested successfully** (no timestamps or metrics recorded here): native multi-agent delegation (the `laravel-*` subagents launched and returned), concurrent child sessions (observed running simultaneously), and the task budget and return protocol (task envelope, budget accounting, return contract operated as specified).
- **Not yet validated:** adversarial permission enforcement — no attempt has yet been made to bypass the permission rules in §3, so their enforcement claims remain static candidates, not runtime-verified; and the full integrated Laravel testing workflow — no complete live multi-agent run of Parts 1–11 has occurred (see the status banner above).
- Native permissions are scope enforcement, not sandboxing; every gap is recorded in §3 — in particular the analyst's shell read-only-ness, the tester's per-task file assignment, execution inside containers, the prefix-matched `*.env*` shell read guards, and the procedural strict/bootstrap analyzer gate.
- Subagent `ask` prompts surface to the client; a client that cannot answer approvals stalls the child task (treated as not-yet-returned, §8).
- `max_parallel_subagents` is an orchestrator planning limit; OpenCode enforces no native concurrency ceiling on `subagent` launches.
- The `steps` frontmatter field can bound a subagent's model steps; it is intentionally unset in the shipped files — set it per project only if you accept truncated work at the limit.
- Budget tiers are operational planning limits, not provider token guarantees.
