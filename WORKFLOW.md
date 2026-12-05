# WORKFLOW.md — Stage Registry, Profiles and Transition Rules

> The registry of every workflow stage: what it needs, what it produces, when it applies, when it is skipped, and what follows it. `START.md` executes this registry; `AGENTS.md` binds every stage. Not every stage is mandatory for every application — the profile and the configuration decide.

## Stage identifiers

| Stage ID | Part | Prompt | Guide |
|---|---|---|---|
| `discovery` | 1 | `prompts/01-discovery.md` | `guides/01-discovery.md` |
| `static-analysis` | 2 | `prompts/02-static-analysis.md` | `guides/02-static-analysis.md` |
| `environment-verification` | 3 | `prompts/03-local-environment.md` | `guides/03-local-environment.md` |
| `baseline` | 4 | `prompts/04-baseline.md` | `guides/04-baseline.md` |
| `functional-analysis` | 5 | `prompts/05-functional-analysis.md` | `guides/05-functional-analysis.md` |
| `test-generation` | 6 | `prompts/06-test-generation.md` | `guides/06-test-generation.md` |
| `test-execution` | 7 | `prompts/07-test-execution.md` | `guides/07-test-execution.md` |
| `iterative-testing` | 8 | `prompts/08-iterative-testing.md` | `guides/08-iterative-testing.md` |
| `coverage-mutation` | 9 | `prompts/09-coverage-mutation.md` | `guides/09-coverage-mutation.md` |
| `controlled-bug-discovery` | 10 | `prompts/10-controlled-bug-discovery.md` | `guides/10-controlled-bug-discovery.md` |
| `final-report` | 11 | `prompts/11-final-report.md` | `guides/11-final-report.md` |

## Execution profiles

| Profile | Stages (in order) | Character |
|---|---|---|
| `source-only` | discovery → static-analysis → functional-analysis → test-generation → final-report | No runnable environment: no bootstrap, no runtime claims. The final report is a **source-only report**; generated tests are delivered as statically reviewed artifacts with runtime status `not-run`. |
| `runtime` | discovery → static-analysis → environment-verification → baseline → functional-analysis → test-generation → test-execution → iterative-testing → (coverage-mutation if enabled) → final-report | Isolated runnable environment: baseline first, execution, adjudication, bounded iteration; concurrency sub-parts of Part 7 and the whole of Part 9 run only when the configuration enables them. |
| `research` | the runtime profile's stages in registry order, then `controlled-bug-discovery` immediately before `final-report` (only when explicitly enabled and approved) | Optional extended evaluation: controlled bug-discovery experiments and repeatability measurements on a disposable isolated worktree. Controlled bug injection is **never** enabled by default. `controlled-bug-discovery`'s inbound transition is from the last **completed** stage before `final-report`: `coverage-mutation` when it ran (enabled), otherwise `iterative-testing` when it ran, otherwise `test-execution` (its hard floor). |

A profile downgrade (runtime → source-only) is allowed when the environment proves unbootable after its own remediation budget; it requires the user's confirmation and is recorded in the state.

## Stage registry

Each entry: applicability, required inputs, expected outputs, quality gates, completion, blocking conditions, automatic next stage.

### `discovery` (Part 1)

- **Applies:** every profile. **Requires:** target repository only (read-only).
- **Outputs:** eight discovery reports with `file:line` evidence, including scenario feasibility and recommended tools.
- **Quality gates:** every claim carries `file:line`; the feasibility report names the applicable profile; no tool recommended without a measured gap.
- **Completion:** all reports exist and reconcile; feasibility verdict recorded.
- **Blocking:** unreadable or non-PHP source.
- **Next:** `static-analysis` (all profiles); `environment-verification` is scheduled by the runtime profile after `static-analysis`.

### `static-analysis` (Part 2)

- **Applies:** every profile. **Requires:** discovery reports.
- **Outputs:** classified static-analysis findings with raw evidence preserved; strict vs bootstrap-dependent analysis separation.
- **Quality gates:** every analyzer run's raw output preserved; every finding classified; the detection gate applied.
- **Blocking:** none (degrades honestly when tools are absent).
- **Next:** `environment-verification` (runtime/research) or `functional-analysis` (source-only).

### `environment-verification` (Part 3)

- **Applies:** runtime and research only. **Requires:** discovery reports; isolated-environment feasibility.
- **Outputs:** verified isolated test environment with isolation evidence, or a recorded environment blocker.
- **Quality gates:** configuration isolation and network isolation proven separately; no existing `.env` overwritten; vendor installed from the committed lock; zero tests executed in this stage.
- **Completion:** bootstrap and test-discovery verified.
- **Blocking:** no isolated environment possible; unsafe host; unresolved `.env` conflict.
- **Next:** `baseline`; on blocking, offer the profile downgrade with the user.

### `baseline` (Part 4)

- **Applies:** runtime and research only. **Requires:** environment-verification outputs.
- **Outputs:** original-suite baseline with per-run raw logs, classification of any unsuccessful test, stability verdict scoped to observed runs.
- **Quality gates:** suite executed as committed; every run's stdout/stderr/exit/wall time preserved separately; failures classified before any fix; one recorded change + one retry per environment blocker maximum.
- **Completion:** baseline verdict recorded (green means "matches what its own tests assert", never correctness).
- **Blocking:** no green or explained baseline achievable within the remediation budget.
- **Next:** `functional-analysis`.

### `functional-analysis` (Part 5)

- **Applies:** every profile. **Requires:** discovery + static-analysis outputs; for a **baseline-informed** analysis, the baseline outputs (already established and verified — never assumed); a **blind** analysis (baseline absent or not yet returned) must state blind and may run before or parallel to `baseline`, with the confidence consequence recorded.
- **Outputs:** functional unit map, business invariants, scenario inventory, bug-candidate inventory with counter-evidence searches, product-decision register, testability assessment, prioritized test backlog.
- **Quality gates:** every candidate has trigger, traced path, counter-evidence record, classification; every scenario has exactly one predetermined expected result and one test class.
- **Blocking:** none (works from source).
- **Next:** `test-generation`.

### `test-generation` (Part 6)

- **Applies:** every profile. **Requires:** the Part 5 backlog (hard requirement); vendor tree read access; prior environment/baseline reports when they exist.
- **Outputs:** generation strategy, generated tests in the target's own framework with predetermined oracles, per-class groups, manifests and traceability CSVs, concurrency battery design (if concurrency rows exist), independent final review, execution-blocker register, handoff plan.
- **Quality gates:** every file passes the static gate list with `file:line` evidence; nothing weakened; counts reconcile (declarations vs expanded cases separate); no test executed.
- **Completion:** final review complete, handoff plan saved.
- **Blocking:** no backlog (run Part 5 first).
- **Next (source-only):** `final-report`. **Next (runtime/research):** `test-execution`.

### `test-execution` (Part 7)

- **Applies:** runtime and research only. **Requires:** test-generation outputs (manifest, oracle/outcome semantics, handoff plan), environment-verification outputs, baseline outputs, functional-analysis candidate registry.
- **Outputs:** revalidation and baseline reproduction; controlled transfer with integrity verification; runtime discovery reconciliation; initial unchanged execution with preserved first-run evidence; failure adjudication ledger; second-engine preflight, positive control and race execution (conditional on `conditional_stages.concurrency_testing`); consolidated execution summary with per-class verdict lines.
- **Quality gates:** baseline reproduced identically before any generated test runs; first-run raw evidence preserved before any modification (and no test is modified anywhere in this stage); every non-passing case gets exactly one adjudicated or explicitly inconclusive outcome; concurrency wording rules enforced ("no reproduction in N valid attempts" never refutes; below-target = inconclusive); integrity hashes verified at transfer and after execution.
- **Completion:** execution summary exists; every executed case has a final category.
- **Blocking:** baseline no longer reproduces; environment unrecoverable within budget; an unproven safety property blocks the concurrency sub-parts (the sequential sub-parts still complete).
- **Next:** `iterative-testing` (runtime/research); when no iteration is needed (reason recorded), advance to `coverage-mutation` if enabled, else `final-report` — the skip never bypasses an enabled `coverage-mutation`.

### `iterative-testing` (Part 8)

- **Applies:** runtime and research only. **Requires:** test-execution outputs (adjudication ledger, results CSV); configuration limits (`limits.max_iterations`).
- **Outputs:** correction ledger, standalone reproductions, additional/regression tests, re-execution results, final evidence-based bug classification, per-iteration checkpoints.
- **Quality gates:** every correction traces to an adjudicated cause; no assertion adjusted merely to obtain a pass; no application business logic modified without a separate per-defect authorization; iteration bounded by configuration; outcome migrations all carry causes.
- **Completion:** stopping condition reached (no addressable failures, or budget exhausted, or only authorization/product-decision items remain).
- **Blocking:** none beyond approvals.
- **Next:** `coverage-mutation` if enabled, else `final-report`.

### `coverage-mutation` (Part 9)

- **Applies:** runtime and research; **conditional** on `conditional_stages.coverage` (and `mutation` for the mutation half). **Requires:** iterative-testing outputs — or, when `iterative-testing` was skipped with its reason recorded (no iteration needed), the `test-execution` outputs (adjudication ledger, results CSV) that iteration would have refined; a compatible coverage driver already available in the verified environment. The skip never bypasses an enabled `coverage-mutation`: the skip and the substituted inputs are recorded in the state.
- **Outputs:** tool-discovery record (including honest limitations when a tool is absent), coverage measurement, uncovered-business-logic analysis, mutation results where feasible, surviving-mutant analysis, targeted improvements, cost record.
- **Quality gates:** nothing installed when the dependency policy forbids it (absence recorded as a limitation instead); raw driver outputs preserved; improvements strengthen oracles, never weaken them; costs measured against the configured ceilings.
- **Completion:** the report exists stating what was measured, what was skipped and why.
- **Blocking:** no compatible driver/tool (this is a recorded skip, not a failure).
- **Next:** `final-report`.

### `controlled-bug-discovery` (Part 10)

- **Applies:** research profile only; **conditional** on `conditional_stages.controlled_bug_discovery` **and** an explicit recorded user approval. **Never** part of ordinary application testing.
- **Requires:** a completed runtime chain (at least through `test-execution`), a disposable isolated worktree created for this purpose, a recorded approval.
- **Position and inbound transition (research profile):** immediately before `final-report`. Inbound from `coverage-mutation` when it ran (enabled); otherwise from `iterative-testing` when it ran; otherwise from `test-execution` — always a **completed** predecessor, never a merely eligible one, with each bypassed stage's skip record carried into this stage's input record.
- **Outputs:** mutation catalog, per-mutant detection ledger, detection-rate analysis, methodology conclusions, strict separation statement, cleanup record.
- **Quality gates:** mutations applied only in the disposable worktree, one at a time, always reverted; nothing from this stage enters the application's real defect records; the worktree is clean at the end.
- **Blocking:** approval absent; no disposable worktree possible.
- **Next:** `final-report` (this stage never feeds application findings into it — only methodology conclusions).

### `final-report` (Part 11)

- **Applies:** every profile (the report shape follows the profile). **Requires:** the profile's completed stages; the workflow state's artifact references and checkpoint summaries.
- **Outputs:** one consolidated final report with every claim evidence-referenced; state updated to complete.
- **Quality gates:** counts recomputed from the CSVs of record; confirmed defects, unconfirmed candidates, refuted candidates, test defects, product decisions, deferred scenarios and limitations all present; reproduction instructions included; the report is profile-honest (a source-only report contains no runtime claims).
- **Blocking:** a hard-blocked predecessor (report the partial state honestly instead of waiting, if the user prefers).
- **Next:** none — the workflow ends. Committing and pushing remain manual, always.

## Dependency and skipping rules

1. A stage runs only when every **hard-required** input exists; soft-required inputs are recorded as absent (with the confidence consequence stated).
2. Profile-excluded stages are skipped and recorded with the profile reason.
3. Conditional stages skipped by configuration are recorded with the flag and value that skipped them.
4. A blocked stage stops its dependents: dependents become blocked-by-inheritance or are skipped when the profile permits (e.g. a blocked `environment-verification` blocks the runtime chain but not the source-only chain — offer the downgrade).
5. Every skip and block lands in `workflow-state.json` (`skipped_stages` / `blocked_stages`) with a reason; nothing is skipped silently.
6. Stopping conditions are always in force: a material blocker, any `AGENTS.md` approval gate, the iteration budget, the conditional-stage ceilings, or a twice-failing correction all stop the automatic advance. The registry has no transition without a stopping condition.
7. A skipped stage never removes an enabled conditional successor: the successor runs on the nearest completed predecessor's outputs, with the skip and the substituted inputs recorded in the state (a skipped `iterative-testing` does not bypass an enabled `coverage-mutation`; a skipped `coverage-mutation` shifts `controlled-bug-discovery`'s inbound transition to the next completed predecessor).

## Multi-agent delegation map (optional)

When `multi_agent.enabled` is true (see `MULTI-AGENT.md` for the protocol, permissions, budget and resumption rules), a stage may execute through bounded delegation. The registry, dependencies, quality gates and stopping conditions below are unchanged; the map only routes work. Only the orchestrator writes the state and holds approvals; the reviewer never writes or runs anything; the tester executes only in the orchestrator-authorized disposable environment. A `Parallelizable with` pairing is valid only when no binding dependency (a `Requires`/`Next` relation in the registry) exists between the paired tasks; every other combination runs serialized.

| Stage | Delegated to | Parallelizable with |
|---|---|---|
| `discovery` | analyst (read-only source discovery) | — (single bounded task) |
| `static-analysis` | analyst | — (single bounded task; `environment-verification` waits for it per the registry) |
| `environment-verification` | — (orchestrator-owned; approvals and environment preparation are serialized) | — (follows `static-analysis` per the registry; never parallelized with it) |
| `baseline` | tester | `functional-analysis` — only while that task is a declared **blind** analysis (a baseline-informed task waits for the baseline's verified evidence first) |
| `functional-analysis` | analyst | `baseline` (blind analysis only — a **baseline-informed** task waits for the baseline's verified evidence first); reviewer oracle verification (within budget) |
| `test-generation` | tester (disjoint generation batches, within `max_parallel_subagents`) | reviewer review of completed batches |
| `test-execution` | tester | reviewer counter-evidence work (read-only) |
| `iterative-testing` | tester (corrections); reviewer (adjudication support) | within budget, disjoint files only |
| `coverage-mutation` | tester (conditional stages only) | — |
| `controlled-bug-discovery` | research profile only; approval-gated; orchestrator-held; positioned immediately before `final-report` (inbound transition per its registry entry) | — (never parallel with other database work) |
| `final-report` | — (orchestrator writes); reviewer verifies final claims first | — |

Hard rules: no concurrent writes to the same file; no independent agents on destructive database operations; environment preparation, migrations and state updates are serialized through the orchestrator; the baseline is established before generated-test execution; test-generation tasks require a completed relevant scenario backlog; a **baseline-informed** functional-analysis task requires the baseline's verified evidence first — only a declared **blind** functional-analysis task may run in parallel with `baseline`, and its outputs must state blind.

## Validation status of the methodology

- **Experimentally validated end-to-end** (on the pilot application): Parts 1–6, and Parts 7.0–7.2 of Part 7 (revalidation, transfer, initial unchanged execution).
- **Implemented methodology, not yet experimentally validated**: Part 7.3–7.7 (adjudication, second-engine preflight, positive control, race execution, execution summary), Part 8, Part 9, Part 10, Part 11, and the entry-point layer itself (`START.md`, `WORKFLOW.md`, the templates, profile/mode automation).
- **Native multi-agent layer (`MULTI-AGENT.md`, the four `.opencode/agents/laravel-*.md` definitions, the `multi_agent` configuration and state sections) — smoke-tested successfully, not yet validated in full**: a completed smoke test confirmed native multi-agent delegation, concurrent child sessions (observed), and the task budget and return protocol. **Not yet validated:** adversarial permission enforcement (no bypass attempt has been run against the permission rules) and the full integrated Laravel testing workflow (no complete live multi-agent run of Parts 1–11). No timestamps or quantitative metrics are recorded for the smoke test; this entry records only what was observed. Reports produced by the not-yet-validated stages must say so when profile-level honesty demands it; the methodology documents remain the binding contract regardless.
