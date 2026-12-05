# Final Evaluation Guide — Part 11

How to run the final-report stage (`prompts/11-final-report.md`) and review the workflow's single consolidated deliverable. Written for the human directing the work.

## What this phase is

The consolidation of the entire workflow into **one concise, evidence-referenced final report**, assembled from the workflow state's checkpoint summaries and the CSVs of record. No new analysis, no new testing, no redundant intermediate reports. Its shape follows the executed profile: a source-only report contains no runtime sections and says so; a runtime report states skipped or blocked stages as one-line status entries.

## Prerequisites

| Requirement | Notes |
|---|---|
| Workflow state | `testing/workflow-state.json` with the stages' artifact references and checkpoint summaries — the consolidation input of record. |
| The stages' outputs | Whatever the profile executed; the report is honest about the rest. |
| Output location | Default `testing/final-report/` inside the target repository. |

## Reviewing the report

1. **Every claim carries an evidence reference.** Spot-check the strongest claims — confirmed defects especially: each needs both its reproduction evidence *and* its independent requirement evidence. An unreferenced claim, however plausible, is a defect in the report.
2. **The lists stay separate.** Confirmed defects, unconfirmed candidates, refuted candidates, test implementation defects, product decisions and hardening opportunities are distinct sections with distinct counts. One merged "issues found" number is a reporting failure.
3. **Counts match the CSVs.** Recompute one or two headline counts from the CSVs of record (scenario/declaration/case counts, per-class verdict lines) and compare. Counts copied from prose summaries drift; this check catches the drift.
4. **Skipped and blocked stages appear.** As one-line status entries with reasons — their absence would silently overstate what was done.
5. **Reproduction instructions actually reproduce.** Take one confirmed defect (if any) and follow its instructions verbatim; they must lead to the recorded evidence.
6. **The limitations section is uncomfortable.** Scoped stability with n named, engine caveats, profile boundaries, and the workflow's own unvalidated-stage disclosure for the parts that produced the results. A clean limitations section means it was skipped.
7. **Source-only honesty.** In a source-only report, generated tests appear with runtime status `not-run` and no runtime vocabulary anywhere.

## Completion criteria

- [ ] The report exists; every section present or status-stated; profile-shaped
- [ ] Every claim evidence-referenced; counts recomputed from the CSVs of record; the outcome vocabulary preserved verbatim
- [ ] Reproduction instructions included for the baseline, the suite and each confirmed defect
- [ ] The workflow state updated: `final-report` complete, remaining work reduced to genuinely outstanding items
- [ ] Nothing committed or pushed; no new testing performed
- [ ] No values from other environments (including this workflow's pilot reports) appear anywhere

## After this phase

The workflow is finished. Everything that follows happens outside it, under your control:

- **Confirmed defects** await fix authorizations — each with a proposed fix already written. Fixing them is normal development work, with the defect-reproduction test turning into the regression gate.
- **Product decisions** in the register need answers; when they land, the linked characterization tests get their expected values updated (only that value changes).
- **Deferred scenarios and inconclusive candidates** are the honest backlog for a future run — a materially changed application means a new workflow run from discovery, not an erratum.
- The application's `testing/` directory holds the complete evidence set: the state, the stage reports, the raw logs, the generated tests and the final report.
