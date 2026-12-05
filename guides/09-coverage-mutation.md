# Coverage and Mutation Testing Guide — Part 9

How to run the conditional coverage/mutation stage (`prompts/09-coverage-mutation.md`) and review its output. Written for the human directing the work.

## What this phase is

The optional measurement stage, conditional on the workflow configuration. It (1) discovers which coverage and mutation tools the target's own dependency set and environment **already provide**, (2) measures code coverage of the full suite, (3) identifies *important* uncovered business logic by mapping the measurement onto the Part 5 functional analysis, (4) runs mutation testing where a compatible tool already exists, and (5) makes targeted improvements — all under the configuration's time ceilings.

Two principles govern it:

- **Record limitations, don't install.** If a driver or mutation tool is absent or incompatible, the phase records the limitation and moves on. Installation is an exception requiring configuration allowance plus an approval gate — never automatic.
- **Numbers are not the goal.** Coverage percentages and mutation scores exist to locate important gaps and weak assertions. A change that raises a number without asserting anything new is not an improvement.

## Prerequisites

| Requirement | Notes |
|---|---|
| Configuration | `conditional_stages.coverage` / `mutation` enabled, with the time ceilings set. |
| A completed execution chain | At minimum Part 7; ideally Part 8, so the measured suite is the corrected suite. |
| The verified isolated environment | Measurements run inside it, exactly as in Part 7. |
| Output location | Default `testing/09-coverage-mutation/` inside the target repository. |

## Reviewing the outputs

1. **Check the tool-discovery verdicts.** Each tool: available / incompatible / absent, with versions and provenance. Anything "installed during discovery" without your explicit approval is a scope violation.
2. **Every number traces to raw output.** Coverage tables reference the preserved driver output; mutation results reference the tool's own logs. Hand-tallied percentages are not acceptable.
3. **The three uncovered categories stay separate.** Uncovered-and-backlogged, uncovered-and-never-analyzed, and covered-but-weakly-asserted. The ranked gap list should be short and importance-driven — a line-level dump means the ranking step was skipped.
4. **Survivor classification before any score.** Equivalent / uncovered boundary / weak assertion / missed behavior, with counts. A bare mutation score hides exactly the information the phase exists to produce.
5. **Improvements carry before/after evidence.** Each one names the concrete assertion that changed and the measured delta; new rows have new identifiers and pass the Part 6 gates; nothing was weakened.
6. **Skipped halves are explained.** Disabled by configuration, tool absent, or ceiling reached — each with its reason in the report.

## Completion criteria

- [ ] Tool discovery recorded with honest verdicts; nothing installed without configuration allowance and approval
- [ ] Coverage measured (or the absence recorded); raw output preserved; costs against ceilings recorded
- [ ] Important uncovered logic identified from the Part 5 map; categories kept separate
- [ ] Mutation run where feasible (or the limitation recorded); survivors classified; improvements targeted and evidenced
- [ ] The report explains every skipped half; the workflow state checkpoint is updated
- [ ] No values from other environments (including this workflow's pilot reports) appear anywhere

## After this phase

- Escaped-mutant and weak-assertion findings feed Part 8's extension rules if you authorize another round; otherwise they are recorded gaps in the final report (Part 11).
- The research profile's controlled bug-discovery experiment (Part 10) is a separate, approval-gated methodology evaluation — it never runs as part of ordinary application testing.
