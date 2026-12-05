# Controlled Bug Discovery Evaluation Guide — Part 10

How to run the optional research stage (`prompts/10-controlled-bug-discovery.md`) and review its output. Written for the human directing the work.

## What this phase is

A **methodology benchmark**, never an application test. Controlled, documented mutations are applied — one at a time, only in a disposable isolated worktree — and the workflow's own test suite is run against each, measuring what the tests detect. The results evaluate the *testing methodology* (which hunting passes, which test classes, which rows catch known defect classes) and produce vacuous-pass suspects. They say nothing about the application's quality, and nothing produced here may ever appear in the application's defect records.

**It never runs during ordinary application testing.** Two independent gates must open first: the configuration flag `conditional_stages.controlled_bug_discovery: true`, **and** your explicit approval recorded in the workflow state. If you did not give that approval, the stage must not run.

## Prerequisites

| Requirement | Notes |
|---|---|
| Both gates open | Configuration flag **and** your recorded explicit approval. |
| A completed runtime chain | The tests being evaluated exist and their execution state is recorded. |
| A disposable isolated worktree | Created for this stage from the target's current commit; discarded afterwards. The approval covers its creation and removal. |
| The verified isolated environment | Measurements run inside it, exactly as in Part 7. |
| Output location | Default `testing/10-controlled-bug-discovery/` inside the target repository, every file labeled as controlled-mutation research. |

## Reviewing the outputs

1. **The separation held.** No controlled-mutation artifact outside the part's directory; no real defect ledger, candidate registry or bug classification modified; the report's title and summary say research.
2. **The worktree discipline held.** Every mutant recorded as a diff and reverted; the ledger shows apply → measure → revert → verify-clean per mutant; no two mutants ran simultaneously; the cleanup record shows the worktree clean against its base commit and discarded.
3. **The catalog is realistic and bounded.** Mutants model the defect classes the workflow actually hunts, each individually justifiable against the application's real code — not filler, not copied from another environment.
4. **Detection attribution is specific.** Detected/missed per mutant with the detecting test rows named; infrastructure failures re-measured, never counted as misses.
5. **Rates carry their sample sizes.** Per defect class and per test class, with the circularity limitation stated plainly: the mutants are designed by the same analysis they evaluate.
6. **Vacuous-pass suspects are named.** Rows that detected nothing across the whole experiment are listed as improvement candidates — that list is the stage's most valuable product.

## Completion criteria

- [ ] Both gates were open and recorded before anything ran
- [ ] Catalog, detection ledger, analysis, cleanup record and report exist; worktree verified clean and discarded
- [ ] Detection rates stated with sample sizes; vacuous-pass suspects named; limitations section includes the circularity statement
- [ ] Strict separation from real defect records verified; every artifact labeled as research
- [ ] No values from other environments (including this workflow's pilot reports) appear anywhere

## After this phase

- The methodology conclusions and vacuous-pass suspects feed the final report's methodology section (Part 11) — never its application-defect sections.
- Vacuous-pass suspects may justify another Part 8 improvement round, under your authorization.
- Repeatability measurements (re-running the experiment for variance) belong to the research profile's extended evaluation, under a fresh approval.
