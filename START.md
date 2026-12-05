# START.md — Single Entry Point for the Autonomous Testing Workflow

> This file drives the **entire** workflow for one target application from one instruction: configuration, stage sequencing, approval handling, resumption and the final report. No other user prompt is needed stage by stage. The user answers approval prompts and reviews stage summaries; everything else proceeds automatically according to the execution mode.
> The workflow is a documented agent-executed **methodology** — prompts, guides and templates — not a standalone testing framework. Do not build orchestration software to run it; follow the steps below.

## Initiation

From the target application's directory, give the agent this single message (edit only the repository path):

```
Read /path/to/laravel-testing-workflow/START.md and run the workflow it defines on this repository — the current working directory is the target application. Follow its steps exactly. First read /path/to/laravel-testing-workflow/AGENTS.md and obey it throughout, wherever the workflow repository happens to live. Use the workflow configuration if one exists, otherwise safe defaults recorded for my review. Continue automatically between stages within the boundaries the workflow defines, stop for approval whenever the workflow requires it, and produce the final report when the workflow finishes or reaches a blocking condition.
```

## Multi-agent mode (optional)

Everything above runs single-agent and remains the always-available fallback. The configuration default is now ordinary multi-agent operation (`multi_agent.enabled: true`, `budget_profile: standard` — see `templates/workflow-config.yaml`); when it is in force, the session must run as the `laravel-orchestrator` agent (installation and agent-selection instructions: `MULTI-AGENT.md` §9). Single-agent operation is selected by `multi_agent.enabled: false`, by the agents not being installed, or by an exhausted delegation budget with `fallback_to_single_agent: true`. The steps below are unchanged except:

- Steps 5–6 may execute through bounded delegation to the `laravel-analyst`, `laravel-tester` and `laravel-reviewer` subagents, one task envelope per task exactly as `MULTI-AGENT.md` defines; the orchestrator still validates every quality gate itself (Step 7).
- Step 8 (state updates) and every safety approval remain orchestrator-only — no subagent ever writes the central state or resolves an approval.
- Parallelism, budget and resumption of delegated tasks follow `MULTI-AGENT.md`.

The single multi-agent initiation message (edit only the repository path):

```
Read /path/to/laravel-testing-workflow/START.md, AGENTS.md, WORKFLOW.md and MULTI-AGENT.md and run the workflow they define on this repository — the current working directory is the target application. Follow their steps exactly and obey AGENTS.md throughout, wherever the workflow repository happens to live. Use the workflow configuration if one exists, otherwise safe defaults recorded for my review. Delegate bounded tasks to the laravel-analyst, laravel-tester and laravel-reviewer subagents per MULTI-AGENT.md within the configured multi-agent budget, verify their deliverables yourself, and fall back to single-agent operation if delegation is unavailable or the budget is exhausted. Continue automatically between stages within the boundaries the workflow defines, stop for approval whenever the workflow requires it, and produce the final report when the workflow finishes or reaches a blocking condition.
```

## Steps

Execute in order. One stage at a time; never preload later stages' instructions.

### Step 1 — Identify the target application

Record the absolute path, the git identity (branch, commit, clean/dirty state) and the stack check (a composer-based PHP application with readable source). If the target is not a composer-based PHP application or its source is not readable, stop and report — it is out of scope.

### Step 2 — Read the configuration or establish safe defaults

Look for the target's workflow configuration (default `testing/workflow-config.yaml`; a path given by the user overrides). If it is missing, derive the effective configuration from `templates/workflow-config.yaml` in the workflow repository, write it into the target's output directory for the record, and record every default you chose. Whatever the source, read and obey `AGENTS.md` — explicitly and unchanged, **including when the workflow repository is outside the target project**; its rules are not relaxed by the repository's location.

### Step 3 — Detect the environment and access capabilities

Read-only probes only (no container starts, no installs, no writes): does an isolated runnable environment already exist and is it verified (a prior Phase 3/4 report set)? Is there an isolated test configuration? Which tools does the target's own dependency set provide? Then set the execution profile from configuration and capability: **source-only** when no runnable environment exists, **runtime** when a verified isolated environment exists, **research** only when the configuration explicitly enables it.

### Step 4 — Initialize or resume the workflow state

Look for `workflow-state.json` in the output directory.

- **Initialize:** create it from `templates/workflow-state.json`, filling target identity, source commit/fingerprint, profile, mode, and the planned stage sequence from `WORKFLOW.md`.
- **Resume:** read the state and its checkpoint summaries, re-read `AGENTS.md`, and resume from the first unfinished eligible stage. Never repeat a completed stage unless its inputs changed materially — if you decide a stage must be repeated anyway, record the decision and the reason in the state.

### Step 5 — Read only the current stage's instructions

From the `WORKFLOW.md` registry, load exactly the current stage's prompt and guide. Do not read later prompts "to prepare".

### Step 6 — Execute the stage

Fill the prompt's inputs from the state's `artifact_references` (paths to prior-stage outputs), then execute the stage fully under `AGENTS.md`. Application-specific artifacts go under the target's output directory, never into the workflow repository.

### Step 7 — Validate the outputs against the stage quality gates

Check every quality gate listed for the stage in `WORKFLOW.md`: required outputs exist, machine-readable results parse, counts reconcile, the write scope is clean. A stage with a failing gate is not complete — fix it before advancing, or mark the stage blocked with the failing gate named; never advance silently past a failed gate.

### Step 8 — Update the workflow state

Append to `workflow-state.json`: the completed/blocked stage, artifact references, a concise checkpoint summary (roughly ten lines: verdicts, counts of record, open items), outstanding approvals, remaining work, and the last-update timestamp. Never rewrite or delete history; the state is append-only in spirit.

### Step 9 — Automatically continue to the next eligible stage

Apply the mode:

| Mode | Behavior |
|---|---|
| `step-by-step` | Stop after every stage; report the summary and the next stage; wait for the user. |
| `semi-autonomous` (default) | Continue automatically unless a material blocker or an approval requirement occurs; report a concise checkpoint after each stage. |
| `autonomous` | Continue automatically within the explicitly pre-approved safe boundaries of the configuration; still stop at every `AGENTS.md` approval gate and every blocker. |

Apply `WORKFLOW.md` dependency and skip rules: profile-excluded stages, disabled conditional stages and missing prerequisites are skipped **with the reason recorded** in the state, never silently.

### Step 10 — Finish

When no stage remains eligible, execute the final-report stage (Part 11). On a blocking condition: write the blocked stage and exactly what is needed to unblock it into the state, then stop and report. Do not commit or push.

## Resumption (a new agent session)

1. Read the target's `workflow-state.json`.
2. Read `AGENTS.md` in the workflow repository.
3. Read only the current stage's prompt and guide.
4. Resume from the first unfinished eligible stage, reusing the checkpoint summaries instead of re-reading raw evidence.
5. Do not repeat completed stages; do not re-derive their results.

In multi-agent mode (`multi_agent.enabled`), resumption additionally reconciles the `multi_agent.delegated_tasks` records first — an interrupted child session is never assumed to be running or completed; see `MULTI-AGENT.md` §8 before re-delegating anything.

## Token and context efficiency (binding)

- Only the current stage's prompt and guide are in context at any time.
- Checkpoint summaries in the state are read before any raw evidence.
- Raw evidence is inspected only when a specific decision needs it.
- Unchanged files are never re-analyzed: compare git identity first.
- Deterministic, machine-readable validation (CSV-aware parses, count reconciliation) is preferred over prose re-reading.
- One concise checkpoint per stage; no redundant intermediate reports; the final report consolidates.
- Related scenarios are batched (generation batches, correction groups, coverage scopes).
- Low-value repeated investigations are stopped and the stop is recorded (bounded iteration).
- Expensive stages — concurrency, coverage, mutation, controlled bug discovery — run only when the configuration enables them.
- The compact budget profile (`budget: compact`) prioritizes critical functional, database-integrity, authorization and transaction behavior and keeps every expensive stage conditional.
