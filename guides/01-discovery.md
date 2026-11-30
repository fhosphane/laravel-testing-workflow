# Discovery Guide — Phase 1

How to run the discovery phase (`prompts/01-discovery.md`) on a PHP/Laravel application, review its output, and decide what comes next. Written for the human directing the work; the prompt itself is written for the agent. Everything here is application-independent: substitute your target repository and follow the same steps.

## Prerequisites

| Requirement | Notes |
|---|---|
| Target repository | A working tree (checkout or local copy) of the PHP/Laravel application to analyze. Read access is sufficient. |
| A coding agent | Any agent capable of reading files and running read-only shell commands. The prompt is agent-independent — no specific tool or provider is assumed. |
| Output location | Decide where the eight reports are written. Default: `testing/01-discovery/` inside the target repository. |
| Host toolchain | **Not required.** Discovery is entirely static: no PHP, composer, database, or Node is needed to produce the reports. The prompt checks which binaries *do* exist on the host and records that as feasibility input — absence of a toolchain is a finding, not an obstacle. |

## Preparing a target repository

1. **Check out a clean, known state.** Note the commit hash. Discovery must see the repository as it is — do not "improve" it beforehand (e.g., do not add a lock file, install `vendor/`, or create `.env` just to help the agent; their absence is legitimate discovery input).
2. **Do not run or modify the application before discovery.** A pre-run, pre-migrated repository produces a different (and less honest) feasibility report.
3. **Know what is present before you start.** Check for: `composer.lock`, `vendor/`, `.env.example`, `.env.testing`, `phpunit.xml` (or Pest config), CI workflow files, Dockerfile/compose files. The prompt handles both presence and absence, but this helps you review the output later.
4. **Protect secrets.** Discovery must never need production credentials. If a real `.env` with live secrets exists in the working tree, remove or redact it before handing the repository to an agent — the prompt forbids copying secret values, but the safest secret is one the agent never sees. Never point the agent at a production database, mail server, or third-party endpoint.
5. **Choose the output location.** The default (`testing/01-discovery/` inside the target) keeps reports next to the code they describe. If you must not touch the target at all, choose an external directory and pass it as `OUTPUT_DIRECTORY`.

## Invoking the discovery prompt

1. **Fill in the inputs** (or accept the defaults):

   | Input | Example |
   |---|---|
   | `TARGET_REPOSITORY` | `/home/user/projects/my-app` (default: agent's working directory) |
   | `OUTPUT_DIRECTORY` | `/home/user/projects/my-app/testing/01-discovery` (default) |
   | `RUNTIME_CONSTRAINTS` | e.g., "no docker commands allowed on this host" if tighter than the prompt's read-only default |

2. **Give the prompt to the agent.** The most portable method is a single message containing the full text of `prompts/01-discovery.md` plus your input values. Alternatively, if the agent can read this repository, reference the file by path and restate the inputs.
3. **State any tighter constraints explicitly** in the same message. The prompt's default allows read-only host checks (binary availability, file inspection); tighten this if your environment forbids it.
4. **Do not add application-specific instructions** (e.g., "focus on the checkout module"). The value of this workflow is a uniform, complete discovery. If you want a deeper look at one area, run the standard prompt first, then follow up afterwards.
5. **Let it run to completion.** Expect a long session on a typical Laravel repository. The agent will read manifests, routes, controllers, models, migrations, tests and CI files, run read-only host checks, and write exactly eight Markdown reports.
6. **Watch the boundaries.** During discovery the agent must not: modify anything outside `OUTPUT_DIRECTORY`, install anything, run the application or its tests, or connect to any live service. If it proposes to, remind it of the execution rules — or stop it.

## Expected outputs

Eight Markdown reports in `OUTPUT_DIRECTORY`:

| File | Answers |
|---|---|
| `technology-inventory.md` | What is this app built with — declared vs locked vs installed versions, PHP compatibility, database, services, CI, and what toolchain exists on this host? |
| `application-map.md` | What does the app do — modules, routes, controllers, validation, auth, business rules, traced flows, and which potential weak spots deserve testing? |
| `database-map.md` | How does it store data — schema, relationships, write locations, transactions, concurrency constructs, file storage? |
| `existing-test-inventory.md` | What tests exist (static mapping only), how are they wired, what has no tests at all? (Coverage is never claimed — it is not measured here.) |
| `scenario-a-feasibility.md` | Which static/security/AI tools can run without bootstrapping the app, what blocks them, what containers could work around it? |
| `scenario-b-feasibility.md` | What is needed to boot an isolated test environment, how good is the existing test infrastructure, what optional layers (coverage, mutation, second DB engine) earn their place? |
| `recommended-tools.md` | Which existing tools to use and in what order, what was evaluated and rejected, and why |
| `summary.md` | The consolidated picture: key findings (consistent counts), blockers, next steps |

## Reviewing the reports

Do not forward the reports to the next phase unreviewed. Work through this checklist:

1. **Spot-check evidence.** Pick 5–10 factual claims at random, open the cited `file:line`. Any mismatch means the report quality is suspect — ask the agent to re-verify that report.
2. **Check certainty labels.** Conclusions that could not be fully verified are marked *inferred*; undeterminable items are marked *unknown*. A report with no labels at all was probably not careful.
3. **Check the declared/locked/installed distinction.** The technology inventory should never state a `composer.json` constraint as if it were the installed version, and should explicitly note a missing lock file or `vendor/`.
4. **Check PHP compatibility derivation.** It should cite the full dependency set (constraints, lock, extensions, CI matrix, container images) — not just the framework's requirement.
5. **Check the bootstrap analysis.** The Scenario A feasibility must show the *verified* way to run the repository's static analysis without bootstrapping (or state that it cannot be verified yet). "Larastan just works" or "Larastan needs bootstrap", stated without repo-specific evidence, is a red flag.
6. **Search for coverage language.** The words "covered", "coverage", or any percentage in the test inventory are violations unless explicitly framed as a static mapping. "Not measured" statements must be present.
7. **Search for bug language.** Weak spots must be labeled *potential*; nothing may be claimed confirmed — nothing has been executed.
8. **Search for pass/fail claims.** The existing suite's status must be unknown until run; only what CI *asserts* may be reported.
9. **Check count consistency.** Weak-spot, untested-feature and blocker counts must match between the detail reports and `summary.md`.
10. **Check host realism.** Feasibility findings must reflect the verified host state (which binaries were actually found), not generic assumptions.
11. **Check infrastructure preference.** Recommendations should extend the existing test stack; rejections should be listed with reasons.
12. **Scan for secrets.** No credential values anywhere.

If you find issues, ask the agent to correct the specific reports — keeping the same format conventions — rather than redoing discovery from scratch.

## Completion criteria

Discovery is complete when:

- [ ] All eight reports exist, each with its required sections populated (or explicitly marked not-applicable, with a reason)
- [ ] Every finding carries `file:line` evidence; *inferred*/*unknown* labels are applied
- [ ] No coverage claims, no confirmed-bug claims, no pass/fail claims exist anywhere
- [ ] Both feasibility reports reflect the verified host environment
- [ ] Every blocker has a resolution path; every recommended tool has prerequisites and a justification
- [ ] All counts are consistent across reports
- [ ] Nothing outside `OUTPUT_DIRECTORY` was modified; nothing was installed or executed

When the criteria are met, the reports become the shared source of truth for both scenarios. Store them with the target (or wherever you directed output) and move on — the next phases consume these reports as their input.

## Common mistakes

1. **Reporting declared constraints as installed versions.** `composer.json` says what is *allowed*; the lock says what is *pinned*; `vendor/` says what is *actually there*. Confusing these produces wrong compatibility analysis.
2. **Deriving PHP compatibility from the framework requirement alone.** A single dependency or extension can narrow the supported range below what the framework allows.
3. **Assuming an analyzer's bootstrap needs — in either direction.** Whether static analysis runs without bootstrapping depends on this repository's composer scripts and configuration. Verify; never assume it works bootstrap-free, and never assume it needs full bootstrap.
4. **Calling test counts "coverage".** Having tests for a feature says nothing about which lines they execute. Static inventory and measured coverage are different things, and only the second requires a running environment.
5. **Presenting potential bugs as confirmed.** A statically spotted race or authorization gap is a *candidate* until reproduced at runtime. Confirmed language in discovery reports is always wrong.
6. **Assuming the existing suite passes.** A green-looking suite that has not been run is an assumption, not a baseline. CI configuration shows intent, not status.
7. **Inventing behavior from names.** Route names, method names, and column names suggest behavior; the cited code proves it. Reports must show the proof.
8. **Inconsistent counts across reports.** If `application-map.md` lists N weak spots, the summary must not say N−1.
9. **Recommending tools because they are fashionable.** A new framework, browser layer, or dashboard earns a place only through a concrete, discovery-backed gap.
10. **Running `composer install`, `artisan`, or the suite "just to check" during discovery.** This violates the read-only premise, mutates the host or the repository, and invalidates the feasibility analysis. Record blockers instead.
11. **Copying secrets into reports.** Report configuration locations, never values.
12. **Letting the agent continue past the stop condition.** Discovery is followed by human review, then by deliberately chosen next phases — not by an agent rolling straight into test generation.

## When runtime access is unavailable

Discovery itself needs no runtime — this is by design. When the host lacks PHP, composer, a database, or network access for installs:

1. **Run discovery anyway.** All eight reports can be produced from source alone. The prompt's read-only host checks will record the toolchain gaps as findings.
2. **The feasibility reports become the action plan.** Each blocker should carry a resolution path (install the toolchain, use container images if a container runtime exists, or accept Scenario A only). Resolve the blockers, then either re-run discovery if feasibility would materially change, or proceed with the existing reports.
3. **Proceed with Scenario A first.** It never requires bootstrap: static analysis, security scanning, and test *generation* all work from source. Generated tests remain **unvalidated** until some environment can execute them — label and store them as such.
4. **Never fake the runtime conclusion.** Do not let the absence of an environment push the agent (or you) into claiming tests were "verified" some other way. Unverified stays unverified until Scenario B runs them.
5. **If a runtime will never exist**, record in `summary.md` that dynamic confirmation is permanently out of scope; Scenario A becomes the terminal path, and its reports must say which findings can never be confirmed.

## After discovery

- Keep the reports with the target as the shared input for both scenarios.
- Do not start Scenario A or Scenario B from this guide — each subsequent phase has its own prompt and guide (see the repository README for implementation status).
- The discovery reports stay valid until the target's dependencies, structure, or host environment change materially; if they do, re-run discovery rather than patching old reports by hand.
