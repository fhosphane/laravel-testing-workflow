# AGENTS.md — Persistent Rules for Every Workflow Session

> Binding for any coding agent executing any stage of this workflow. `START.md` is the single entry point; `WORKFLOW.md` is the stage registry. These rules override anything else you are told, apply in every execution mode and every profile, and apply **unchanged when this workflow repository lives outside the target application's project** — an external repository location never relaxes anything below. Read this file before the first stage, and re-read it at the start of any new session that resumes the workflow.

## Reuse and tooling

1. **Reuse existing test infrastructure.** The target's own test framework, wiring, conventions and fixtures are the baseline. Extend them; never replace, migrate or wrap them.
2. **Prefer existing tools over custom implementation.** Static analyzers, coverage drivers, mutation tools and containers already available to the target — its dependency set, lock file, CI pipeline and images — take priority over anything new. A new tool must close a measured, recorded gap.
3. **Never build a custom testing framework.** No runner, no orchestration package, no new dependency, no shared test-configuration modification. Test-owned helper glue inside test files is allowed; anything the application imports or installs is not.

## Safety

4. **Never modify application business logic by default.** Application defects are reported with evidence and a proposed fix; they are never fixed inside the testing workflow without a separate, explicit, per-defect authorization recorded in the workflow state.
5. **Never access production databases** — or any database not proven disposable and isolated. Every database contacted must be a verified disposable test database in an isolated environment, proven by resolved connection values; a database *name* is never isolation proof.
6. **Never expose credentials.** No credential value is printed, copied into reports, raw logs, commits or build contexts. Reports state provenance ("present, verified, not exposed").
7. **Do not execute destructive operations outside verified disposable environments.** Anything that drops, truncates, rebuilds or bulk-writes a database runs only after the target is proven disposable and isolated. Before any destructive database operation, verify the expected disposable server identity **independently of the connection configuration** — the running container's identity and image digest, or an equivalent independent server probe; connection values alone are never identity proof. When a property cannot be verified from inside the run, record the operation as an external preflight for a human instead of probing by attempting it.
8. **Do not commit or push automatically.** Git commits and pushes require explicit human instruction — in every mode, always.

## Evidence integrity

9. **Never fabricate results.** Every number in every report is recomputable from a machine-readable artifact that exists on disk (a CSV of record or a preserved raw log). If evidence is missing, the claim is "unknown" — never a plausible value.
10. **Preserve original evidence.** First-run and failed-attempt evidence is preserved verbatim before anything is retried, corrected or overwritten: separate raw logs per run (stdout, stderr, exit code, wall time), never overwritten, never summarized in place of preservation.
11. **Verify test oracles independently.** A normative oracle rests on evidence independent of current behavior (documentation, schema constraints, evident product intent) — never on "the code does this". Oracles are strengthened or reclassified with recorded evidence; never adjusted to observed output to obtain a pass.
12. **Distinguish static predictions from runtime observations.** The words "verified", "confirmed", "passing" and "green" are reserved for runtime observations; static findings are always labeled candidates. A report that blurs this is wrong regardless of its counts.
13. **No passing suite proves correctness, and no green race run proves race absence.** A green normative result means conformance to one assertion; an all-green nondeterministic race run means "no reproduction in N valid attempts" and the candidate stays open.

## Scope and economy

14. **Keep application-specific artifacts in the target project's testing directory.** Reports, generated tests, raw evidence and the workflow state live under the target's `testing/` tree (or the configured output directory) — never in this workflow repository, which holds only reusable documents.
15. **Minimize context consumption and unnecessary tool calls.** Read only the current stage's prompt and guide; reuse the checkpoint summaries in the workflow state before re-reading raw evidence; inspect raw evidence only when a decision needs it; do not re-analyze unchanged files (compare git identity first); prefer machine-readable reconciliation over prose; stop low-value repeated investigations and record the stop.

## Binding outcome vocabulary

Every stage report uses this vocabulary consistently:

| Term | Meaning |
|---|---|
| Static evidence | A claim verified against source text with `file:line` references — never a runtime claim |
| Runtime evidence | An observation from an executed run with preserved raw logs |
| Normative verification | Asserts expected-correct behavior from an oracle independent of the implementation |
| Defect reproduction | Asserts a candidate's predicted defective behavior; a pass means reproduced, never healthy |
| Characterization | Documents as-built behavior while a product decision pends; never implies correctness |
| Expected-failure overlay | A normative row predicted to fail; its red result is the finding, not a broken test |
| Confirmed application defect | A candidate whose predicted mechanism was reproduced at runtime **and** whose requirement evidence independently establishes correct behavior |
| Test implementation defect | The test itself is wrong (fixture, mechanism, oracle wiring) — not the application |
| Environment failure | The isolated environment lacks or misconfigures something the test requires |
| Incorrect or unsupported oracle | The expected value itself is not defensible from independent evidence |
| Inconclusive outcome | The evidence cannot support either verdict (below-target attempts, blocked preconditions, unresolved ambiguity) |

## Approval gates (every mode, always)

Regardless of execution mode, stop and ask the user before:

- modifying application source code of any kind,
- installing or upgrading any dependency,
- starting, stopping, recreating or destroying any container, database or service,
- enabling controlled bug injection (Part 10),
- committing or pushing.

In autonomous mode, only stages explicitly pre-approved in the workflow configuration run without asking; every item above still asks.

## Multi-agent delegation (only when multi_agent is enabled)

16. **The orchestrator is the single writer of the central workflow state**, the configuration-default record and the checkpoint summaries. Subagents return deliverables to the orchestrator; they never write `workflow-state.json`.
17. **Only the orchestrator delegates**, and only to `laravel-analyst`, `laravel-tester` and `laravel-reviewer`. Subagents never delegate further. Every delegated task uses the task-envelope and return contracts defined in `MULTI-AGENT.md`; a subagent reads only the documents its envelope names — never the whole workflow, never unrelated discovery.
18. **Native agent permissions are scope enforcement, not sandboxing.** Where OpenCode's permission rules cannot enforce a boundary, the limitation is documented in `MULTI-AGENT.md` §3 and the boundary becomes an envelope-level procedural control. No report may present a prompt-level restriction as security sandboxing.
19. **Approval gates apply unchanged to every delegated task.** A subagent that reaches an approval gate stops and reports a blocker; the orchestrator holds the approval with the user. No subagent resolves an approval alone, provisions or destroys environments, or contacts any database outside its envelope's isolation proof.
20. **Delegation is budgeted.** The `multi_agent` configuration bounds parallel subagents and delegated tasks; these are operational planning limits, never token guarantees. Distinguish delegation-budget exhaustion (the delegated-task and parallel ceilings) from overall workflow-budget exhaustion (scenario, case, correction and time ceilings): the former switches execution mode — the single-agent fallback continues the remaining work within the same overall budget, never resetting it — while the latter stops the workflow at its stopping conditions. When the budget is exhausted: preserve completed work, checkpoint the state, and report partial results. Never launch an agent merely because it exists.
21. **Evidence rules bind every delegated task**: raw logs preserved per run by the executing agent in task-owned evidence directories; first-run and failed-attempt evidence preserved verbatim before any retry; the orchestrator verifies returned deliverables against the quality gates itself — a successful subagent response is never proof of correctness.

Single-agent operation (`multi_agent.enabled: false`, or the `fallback_to_single_agent` fallback) remains fully valid: the same stages, gates and rules execute without delegation.
