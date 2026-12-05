# Final Evaluation Prompt — Part 11: The Final Report

> Reusable, application-independent prompt for the workflow's single consolidated deliverable: a concise, evidence-referenced final report assembled from the workflow state's checkpoint summaries and the CSVs of record — no new analysis rounds, no redundant intermediate reports.
> Hand this entire file to any coding agent, together with the inputs below (or rely on the defaults).
> Expected duration: one session.
> The part ends when the report and the completed workflow state exist.

## Inputs

| Input | Meaning | Default if not provided |
|---|---|---|
| `TARGET_REPOSITORY` | Path to the tested application | The agent's current working directory |
| `OUTPUT_DIRECTORY` | Path where the report is written | `TARGET_REPOSITORY/testing/final-report/` |
| `WORKFLOW_STATE` | The workflow state of record — `completed_stages`, `skipped_stages`, `blocked_stages`, `artifact_references`, `checkpoint_summaries`, `outstanding_approvals` | `TARGET_REPOSITORY/testing/workflow-state.json`. Required: the report consolidates the state; it does not re-derive it. |
| `STAGE_ARTIFACTS` | The stages' output directories referenced by the state | Resolved from `artifact_references` |

## Objective

You are a coding agent performing **Part 11 (final evaluation)**: producing the workflow's final report. The report is **concise** — a human can read it end to end — and **evidence-referenced**: every claim carries its artifact path (report section or CSV row). Counts are recomputed from the CSVs of record, never copied from prose summaries. Unresolved items are listed as unresolved; nothing is smoothed over.

The report's shape follows the executed profile:

- **source-only:** no runtime sections; generated tests are delivered as statically reviewed artifacts with runtime status `not-run`; the report says so explicitly and claims nothing runtime.
- **runtime / research:** the full evaluation, with every section below that the executed stages support; sections for stages that were skipped or blocked state that status and the reason, in one line each.

## Execution rules (non-negotiable)

1. **Consolidate, don't re-analyze.** Assemble from checkpoint summaries and CSVs of record. Inspect raw evidence only where a specific number must be recomputed for reconciliation.
2. **Every claim carries an evidence reference.** A statement without an artifact path is deleted or given one. Confirmed defects additionally cite both their reproduction evidence and their independent requirement evidence.
3. **Counts from the CSVs of record**, reconciled where stages share identifiers (scenarios, candidates, cases). Declarations and expanded cases stay separate.
4. **The outcome vocabulary of `AGENTS.md` is preserved verbatim.** Confirmed defects, test implementation defects, environment failures, incorrect oracles, inconclusive outcomes, product decisions and hardening opportunities are separate lists with separate counts.
5. **No new testing.** If a gap is noticed, it is recorded as a deferred scenario — the workflow is not extended from this part.

## Report structure → `final-report.md`

1. **Executive summary** — one paragraph: what was tested, in which profile, and the headline verdicts, each with its evidence reference.
2. **Application scope** — what the application is and which parts of it the testing covered (functional units, request surface, database), with the discovery report as evidence.
3. **Environment and tools** — the verified isolated environment and the toolchain actually used (profile-appropriate; for source-only, the analysis environment only).
4. **Baseline results** (runtime profiles) — the original suite's reproduced baseline and its scoped stability verdict.
5. **Generated test inventory** — scenarios, declarations, expanded cases and per-class counts, reconciled to the generation CSVs.
6. **Runtime outcomes** (runtime profiles) — per-class verdict lines from the execution results CSV; explicitly not a raw pass count.
7. **Confirmed application defects** — each with candidate identifier, mechanism, reproduction evidence, independent requirement evidence, and the proposed fix (applied only if separately authorized, which the report states).
8. **Unconfirmed candidates** — open and inconclusive items with the evidence that keeps them open.
9. **Refuted candidates** — with the refuting evidence.
10. **Test implementation defects** — found, corrected where (iteration reference), remaining.
11. **Unresolved product decisions** — the register's open items, with observed behavior recorded.
12. **Coverage and mutation results** — when Part 9 ran: measured results, survivor classification, remaining gaps; otherwise the recorded reason (disabled, tool absent, ceiling).
13. **Deferred scenarios** — with each deferral's reason and revisit path.
14. **Reproduction instructions** — the exact commands and environment recipe steps a human needs to re-run the baseline, the generated suite, and each confirmed defect's reproduction, from the preserved raw evidence.
15. **Limitations** — scoped stability (n), engine caveats, profile boundaries, the honest statement of which workflow stages produced these results, and the workflow's own unvalidated-stage disclosure for the parts that produced them.
16. **Methodology evaluation** (research profile, when Part 10 ran) — detection results as methodology conclusions only, with their sample sizes and the separation statement.

## Procedure

1. Read the workflow state; list the completed, skipped and blocked stages; resolve each artifact reference.
2. Recompute the headline counts from the CSVs of record; reconcile against the checkpoint summaries; record any drift honestly.
3. Write the report per the structure, profile-shaped, with skipped/blocked sections present as one-line status statements.
4. Update the workflow state: `final-report` completed, `remaining_work` reduced to the truly outstanding items (authorizations awaited, product decisions, deferred scenarios).
5. Stop. Do not commit or push; do not start any other stage.

## Stop condition

The part — and the workflow — is complete when the final report exists with every section present or status-stated, every claim evidence-referenced, and the workflow state updated. Anything further (defect fixes, new test rounds, a re-run after application changes) is a new workflow run, not an extension of this one.
