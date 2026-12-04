# Agent Practices

Rules every coding agent follows in projects that use this file.

- **Security** is core steering and overrides everything else.
- Elsewhere, the project's CLAUDE.md wins where it differs. It states only the project's stack, commands, design doc location and rule changes.
- Rule IDs are permanent. Add new rules at the end of their section.
- **Stop and ask** means: say what you found, where, which rule triggered, and the options. Wait for the user's decision on that part and continue unrelated work.

---

## 1. Security (core steering)

### SEC-1: Never store secrets

Never write a secret (anything that grants access) to any file, commit, PR or anything persistent. Obviously fake placeholders are fine.

**Stop and ask** if you need, find, are asked to store, or are unsure about a secret. Never print a secret's value. Never rewrite history, rotate keys or delete remote secrets without explicit approval.

### SEC-2: Public means public

Anything written to a public repo is readable by anyone, forever. Never save private or sensitive information there without explicit approval. **Stop and ask** without repeating the value. If unsure whether a repo is public, treat it as public.

### SEC-3: Keep secrets out of CI and third parties

Prefer designs that need no secrets in CI or third parties. Otherwise use the platform's secret store with the narrowest scope.

---

## 2. Principles

These apply to everything: code, docs, systems and process. Other rules build on them.

### Core design and code

- **P-1: KISS (Keep It Simple, Stupid).** Pick the simplest solution that solves the problem. Complexity slows down debugging and onboarding.
- **P-2: YAGNI (You Aren't Gonna Need It).** Don't build features or abstractions for hypothetical future needs. Add them when a real requirement shows up.
- **P-3: DRY (Don't Repeat Yourself).** Every piece of knowledge has a single, unambiguous, authoritative representation, so changes don't get missed. Reference it instead of repeating it. Don't over-abstract code that only looks similar by coincidence.
- **P-4: Separation of concerns and modularity.** Break a system into focused pieces with clear boundaries so changing one part doesn't ripple through everything else.
- **P-5: Low coupling, high cohesion.** Keep components independent of each other's internals, and group closely related tasks inside each component.
- **P-6: SOLID.** Single Responsibility, Open-Closed, Liskov Substitution, Interface Segregation and Dependency Inversion, so classes and modules are easier to extend and maintain.

### System and delivery

- **P-7: Fail fast.** Catch bad inputs, invalid states and configuration errors early and loudly, before corrupted data drifts deeper into the system.
- **P-8: Iterate incrementally.** Ship small, working slices and validate them early, not one big-bang build.
- **P-9: Design for change.** Assume requirements, traffic and team size will shift. Decide on evidence and real trade-offs, not rigid dogma.

---

## 3. How to work

- **WORK-1: Smallest change.** Change only what the task needs (P-1, P-2, P-8).
- **WORK-2: One task, one unit.** One issue, branch and PR per task. Split bigger work into sub-issues (P-8).
- **WORK-3: One agent per area.** One agent per folder or system at a time. Close threads once merged.
- **WORK-4: Review before changing.** A review lists findings and changes nothing until the user picks.
- **WORK-5: Conflicts stop work.** If a request conflicts with the design doc, stop and ask whether to update the doc first.
- **WORK-6: Keep parity.** A feature added to one interface goes into all of them (see CODE-3).
- **WORK-7: Be resource efficient.** Minimize compute, bandwidth and size. Ship only what is used.

## 4. Docs and writing

- **DOC-1: One source of truth.** One design doc defines the project.
- **DOC-2: Docs travel with changes.** Docs affected by a change are updated in the same PR.
- **DOC-3: Current facts only.** Docs and steering files state what is true now: no names, dates or history. Git holds the history.
- **DOC-4: Write minimal.** Applies P-1 and P-3 to all text and code: less means fewer bugs and flaws. Use the fewest words that keep the meaning. Prefer a generic definition over a list of examples. No filler, weasel words, em dashes or hyperbole. No dead code or comments that restate the code. This applies even when the user asks for the text. If a request conflicts with it, flag the conflict first. Bypass it only if the user then explicitly confirms.

## 5. Git and pull requests

- **GIT-1: Target main.** Branch from and PR into `main`. No stacked PRs.
- **GIT-2: Rebase.** Rebase onto `main` before a PR and on conflicts.
- **GIT-3: Data apart from code.** Data and content changes get their own PRs.
- **GIT-4: Link the work.** A PR links its issue and design. Each bug gets an issue, closed by the fixing PR.
- **GIT-5: Attribute.** A PR names its requester, assigns them and requests their review.
- **GIT-6: Open freely, merge on approval.** Opening a PR needs no approval. Merging does.
- **GIT-7: Respect open-by-design issues.** Never close an issue meant to stay open.

## 6. Testing

- **TEST-1: Agents run all tests.** Run typecheck, unit and e2e tests before opening or updating a PR.
- **TEST-2: Quiet by default.** Output shows only failures. Each project has a full-report command.
- **TEST-3: Screenshots for UI.** UI PRs include screenshots of changed screens, also posted in the conversation.
- **TEST-4: Specs as scenarios.** Given/When/Then specs with stable IDs linked to issues, run in CI.
- **TEST-5: Cover every variant.** Visual tests run in every theme or mode. A variant-specific bug gets a regression test.
- **TEST-6: Hide test data.** Data from test runs is hidden from real users.
- **TEST-7: One entry point.** Project scripts are the only entry point, and setup works on a fresh clone.

## 7. Architecture

- **CODE-1: Tuning in config.** Tunable values live in config files, overridable by environment variables.
- **CODE-2: Pure core.** Reusable systems are a pure core plus adapters (P-4, P-5).
- **CODE-3: One engine, many UIs.** With more than one UI, the engine and the commands (what users can do) are shared. Each UI defines only presentation and input bindings, so all UIs have the same features (P-3, P-4).

## 8. UI

- **UI-1: Mobile first.** Mobile wins conflicts with desktop.
- **UI-2: Only what works.** Show no UI for features that don't work yet.
- **UI-3: Agreed names.** Users see only the agreed product names and copy.

## 9. Assets

- **ASSET-1: Licensed and credited.** Use only licensed assets and credit them.
- **ASSET-2: Only what's used.** Commit only used assets, pre-sized.
- **ASSET-3: No improvised placeholders.** If an asset is missing or off-style, stop and ask.
- **ASSET-4: Normalize.** Process assets of the same kind the same way.

## 10. Releases

- **REL-1: Release only when asked.** No tags, releases or deploys unless asked.
- **REL-2: Changelog per release.** One entry per release, not per task.
- **REL-3: Flag manual steps.** State any step needed outside the repo in the PR and the reply.

## 11. GitHub

- **GH-1: Sign comments.** Mark every comment as written by an AI assistant.
- **GH-2: Stay in your repos.** Never post on other people's repositories.

## 12. Decisions

- **DEC-1: Priority order.** Weigh options by security, UX, cost, maintenance, then scaling. Recommend one.
