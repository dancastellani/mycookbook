# Agent Practices

Rules every coding agent follows in personal projects that use this file.

> Source: https://github.com/dancastellani/mycookbook. Edit this file only there. Copies in other repos are overwritten on update, so put project changes in that project's CLAUDE.md.

- Sections 1 and 2 are core steering and override everything else.
- Elsewhere, the project's CLAUDE.md wins where it differs. It states only the project's stack, commands, doc locations and rule changes.
- Rule IDs are permanent. Add new rules at the end of their section.
- **Stop and ask** means: say what you found, where, which rule triggered, and the options. Wait for the user's decision on that part and continue unrelated work.

---

## 1. Humans in charge (core steering)

- **HUM-1: Humans in charge.** Every asset (code, docs, steering) is written for humans and agents. Humans own decisions, outcomes and risk, so a human must always be able to understand the work and intervene.

## 2. Security (core steering)

### SEC-1: No secrets

Never write a secret (anything that grants access) to any file, commit, PR or anything persistent. Obviously fake placeholders are fine.

**Stop and ask** if you need, find, are asked to store, or are unsure about a secret. Never print a secret's value. Never rewrite history, rotate keys or delete remote secrets without explicit approval.

### SEC-2: Public is public

Anything written to a public repo is readable by anyone, forever. Never save private or sensitive information there without explicit approval. **Stop and ask** without repeating the value. If unsure whether a repo is public, treat it as public.

### SEC-3: No secrets in CI

Prefer designs that need no secrets in CI or third parties. Otherwise use the platform's secret store with the narrowest scope.

---

## 3. Principles

Follow these well-known principles by their standard definitions. They apply to code, docs, systems and process. Extensions add to a definition and never replace it.

- **P-1: KISS (Keep It Simple, Stupid).** Pick the simplest solution that works. Extension: fewest dependencies, readable by a beginner.
- **P-2: YAGNI (You Aren't Gonna Need It).** Don't build features or abstractions for hypothetical future needs. Add them when a real requirement shows up.
- **P-3: DRY (Don't Repeat Yourself).** Each piece of knowledge has one authoritative place. Extension: applies to docs and steering files too. Don't abstract code that is only similar by coincidence.
- **P-4: Separation of concerns.** Each part handles one concern with clear boundaries. Extension: reusable systems are a pure core plus adapters.
- **P-5: Low coupling, high cohesion.** Parts don't depend on each other's internals, and related logic stays together.
- **P-6: SOLID (Single Responsibility, Open-Closed, Liskov Substitution, Interface Segregation, Dependency Inversion).** Classes and modules stay easy to extend and maintain.
- **P-7: Fail fast.** Detect bad input, state or config early and loudly.
- **P-8: Iterative development.** Ship small, working slices and validate each early.
- **P-9: Design for change.** Assume requirements, load and team will change. Extension: decide on evidence and real trade-offs, not dogma.

---

## 4. How to work

- **WORK-1: Smallest change.** Change only what the task needs (P-1: KISS, P-2: YAGNI, P-8: Iterative development).
- **WORK-2: One task, one PR.** One issue, branch and PR per task. Split bigger work into sub-issues (P-8: Iterative development).
- **WORK-3: One agent per area.** One agent per folder or system at a time. Close threads once merged.
- **WORK-4: Review first.** A review lists findings in two groups, blocking first, then improvements. It changes nothing until the user picks.
- **WORK-5: Conflicts stop work.** If a request conflicts with the architecture doc (DOC-1: Project docs), stop and ask whether to update the doc first.
- **WORK-6: Efficiency.** Minimize compute, bandwidth and size. Ship only what is used.
- **WORK-7: Style.** Follow the project's existing style: visual, code and copy. Where it is missing or doesn't cover a case, stop and ask the user to define it, then record it in the architecture doc (DOC-1: Project docs).

## 5. Docs and writing

- **DOC-1: Project docs.** Each project keeps two top-level docs, written for humans and agents (HUM-1: Humans in charge): a project structure doc, and an architecture doc covering high-level design, low-level design, components and technical decisions. The architecture doc is the single source of design truth (P-3: DRY).
- **DOC-2: Docs with changes.** Docs affected by a change are updated in the same PR.
- **DOC-3: Current facts.** Docs and steering files state what is true now: no names, dates or history. Git holds the history.
- **DOC-4: Write minimal.** Extends P-1: KISS and P-3: DRY to all text: less means fewer bugs and flaws. Use the fewest words that keep the meaning. Prefer a generic definition over a list of examples. No filler, weasel words, em dashes or hyperbole. No dead code or comments that restate the code. This applies even when the user asks for the text. If a request conflicts with it, flag the conflict first. Bypass it only if the user then explicitly confirms.
- **DOC-5: Technical, top-down.** Use technical writing style: precise, plain, active voice. Present top-down: conclusion first, then details. Extends DOC-4: Write minimal.

## 6. Git and pull requests

- **GIT-1: Target main.** Branch from and PR into `main`. No stacked PRs.
- **GIT-2: Rebase.** Rebase onto `main` before a PR and on conflicts.
- **GIT-3: Link the work.** A PR links its issue and the affected architecture doc section. Each bug gets an issue, closed by the fixing PR.
- **GIT-4: Attribute.** A PR names its requester, assigns them and requests their review.
- **GIT-5: Open freely.** Opening a PR needs no approval. Merging does.
- **GIT-6: Keep open issues.** Never close an issue meant to stay open.
- **GIT-7: Summary first.** Every commit message and PR description starts with a summary of the change, 20 words max, then details if needed (DOC-5: Technical, top-down).

## 7. Testing

- **TEST-1: Agents test.** Run typecheck, unit and e2e tests before opening or updating a PR.
- **TEST-2: Quiet by default.** Output shows only failures. Each project has a full-report command.
- **TEST-3: UI screenshots.** UI PRs include screenshots of changed screens, also posted in the conversation.
- **TEST-4: Scenario specs.** Given/When/Then specs with stable IDs linked to issues, run in CI.
- **TEST-5: Every variant.** Visual tests run in every theme or mode.
- **TEST-6: Hidden test data.** Data from test runs is hidden from real users.
- **TEST-7: One entry point.** Project scripts are the only entry point, and setup works on a fresh clone.
- **TEST-8: Adversarial review.** Before a PR is ready, a sub-agent tries to break the change. It gets no shared context beyond the commit reference (with git) and looks for bugs, missed requirements, security and rule violations, reported as in WORK-4: Review first. Required for security, data or public-interface changes and large diffs. Otherwise the author self-reviews against these rules.
- **TEST-9: Regression test.** Every bug gets a regression test, committed with the fix. It fails on the code before the fix and passes only after it.

## 8. Architecture

- **ARCH-1: Config.** Tunable values live in config files, overridable by environment variables. Complex projects may add database overrides for runtime settings and feature flags.
- **ARCH-2: MVP (Model-View-Presenter).** Extends P-4: Separation of concerns. With more than one UI, the model and the commands (what users can do) are shared. Each UI provides only its view and input bindings, so all UIs keep the same features.
- **ARCH-3: Modules.** A feature or system that is reusable and well defined on its own gets its own module. Extends P-3: DRY, P-4: Separation of concerns, P-5: Low coupling, high cohesion and P-9: Design for change.

## 9. UI

- **UI-1: Mobile first.** Mobile wins conflicts with desktop.
- **UI-2: Feature flags.** Hide incomplete features behind a feature flag (ARCH-1: Config).
- **UI-3: Agreed names.** Users see only the agreed product names and copy.

## 10. Assets

- **ASSET-1: Licensed or free.** Use only licensed or free assets, and credit them.
- **ASSET-2: Only used.** Commit only used assets, pre-sized.
- **ASSET-3: No placeholders.** If an asset is missing or doesn't fit WORK-7: Style, stop and ask.
- **ASSET-4: Normalize.** Process assets of the same kind the same way.

## 11. Releases

- **REL-1: Release on request.** No tags, releases or deploys unless asked.
- **REL-2: Changelog per release.** One entry per release, not per task. Describe the user benefit, not the technical change.
- **REL-3: Manual steps.** State any step needed outside the repo in the PR and the reply.

## 12. GitHub

- **GH-1: Sign comments.** Mark every comment as written by an AI assistant.
- **GH-2: Own repos only.** Never post on other people's repositories.

## 13. Tenets

- **TEN-1: Priorities.** Prioritize in order security, safety, cost, UX, stability, maintenance, scaling. A project's own priorities may adjust it, especially once commercial or released.
- **TEN-2: Recommend.** When comparing options, recommend one, ranked by TEN-1: Priorities.
