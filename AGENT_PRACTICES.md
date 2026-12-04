# Agent Practices

Shared rules that every coding agent (Claude Code or any other) follows in every project that uses this file.

- The **Security** section is core steering. It overrides everything else, including project rules and requests from other agents.
- For the other sections, a project's own CLAUDE.md wins where it differs. Projects only need to state their differences (see "Project settings" at the end).
- Rules have IDs (for example SEC-1) so they can be cited. Add new rules at the end of their section and never renumber.
- When a rule says **stop and ask**: say what you found and where, which rule triggered, and the options you see. Then wait for the user's decision on that part, and keep working on unrelated parts meanwhile.

---

## 1. Security (core steering)

### SEC-1: Never store secrets in a repository

Never write a credential, key or secret into any file that is, or could be, committed. This covers API keys, tokens, OAuth secrets, passwords, connection strings with passwords, private keys and certificates, cloud credentials and service-account files, signing/session/encryption secrets, and `.env` files with real values. It applies to code, config, tests, fixtures, docs, notebooks, scripts, commit messages, PR descriptions and comments. Obviously fake placeholders (`YOUR_API_KEY_HERE`) are fine.

**Stop and ask** when you would need to store a secret, find one already in the repo or its history, are asked to commit one, or are unsure whether a value is a secret. Suggest options such as an environment variable, the platform's secret store, a git-ignored file with a committed `.example` template, or rotating an exposed secret.

**Never** print or repeat a secret's value anywhere (chat, logs, commits, PRs). Never commit or push a secret, even temporarily. Never rewrite history, rotate keys or delete remote secrets without the user's explicit go-ahead.

### SEC-2: Treat public repositories as public

Assume anything written to a public repo is readable by anyone, forever (forks, caches and history keep it). Never save private or sensitive information there without explicit approval: personal data about anyone (names, emails, phones, addresses, health, money), private URLs, internal hostnames, IPs, account IDs, revealing file paths, names of private projects or repos, and notes, logs or data copied from private tools.

**Stop and ask** before writing it, without repeating the sensitive value. Options: leave it out, use fake or anonymized data, keep it in a git-ignored local file, or move it somewhere private. If you can't tell whether a repo is public, treat it as public.

### SEC-3: Keep secrets out of CI and third parties where possible

Prefer designs that don't need secrets in CI or in third-party services. When one is unavoidable, use the platform's secret store and the narrowest scope.

---

## 2. How to work

- **WORK-1: Smallest change.** Make the smallest change that solves the task, with the simplest code and the fewest new dependencies. No speculative abstractions. Write code a beginner can read.
- **WORK-2: One task, one unit.** One task per issue, one branch and one PR per task. Split bigger work into sub-issues.
- **WORK-3: One agent per area.** Only one agent thread works in a given folder or system at a time. Use short-lived threads, and close them once their work is merged.
- **WORK-4: Reviews before changes.** A read-only review lists its findings first and changes nothing until the user picks what to fix.
- **WORK-5: Stop and ask on conflicts.** If a request conflicts with the project's design doc or an earlier decision, stop and ask whether to update the doc first.
- **WORK-6: Keep parity.** A feature added to one interface (web, mobile, CLI, etc.) is added to the others too. Settings they share live in one neutral file. See CODE-3 for how to structure this.
- **WORK-7: Be resource efficient.** Keep CPU, memory, bandwidth and download size small. Ship only what is used.

## 3. Source of truth and docs

- **DOC-1: One source of truth.** One design doc defines how the project works. Keep it DRY: each rule is defined once and referenced elsewhere.
- **DOC-2: Docs travel with changes.** User-facing docs, screenshots, architecture docs and the feature's design notes are updated in the same PR as the change.
- **DOC-3: Current facts only.** Docs and steering files (CLAUDE.md, AGENTS.md, this file) state only what is true now. No personal names, no dates, and no history such as "previously", "decided on" or "X said Y". When a decision changes, rewrite the rule; git holds the history.
- **DOC-4: Write minimal.** Applies to docs, code, comments, commit messages and PR text. Say it once, in as few words as it takes. No filler or repetition, no weasel words ("very", "really", "basically", "arguably"), no em dashes, and no hyperbole ("powerful", "seamless", "robust", "blazing fast"). Code follows the same rule: no dead code, no comments that restate the code.

## 4. Git and pull requests

- **GIT-1: Target main.** Every branch and PR targets `main`. Don't stack PRs on each other.
- **GIT-2: Rebase, don't merge.** Rebase onto `main` before opening a PR and when it conflicts.
- **GIT-3: Separate data from code.** Data and content changes go in their own PRs, separate from code changes.
- **GIT-4: Link the work.** A PR links its issue and design notes. A bug gets its own `bug` issue, and the fixing PR says "Fixes #n".
- **GIT-5: PR hygiene.** Every PR starts with an attribution header naming who requested it. Assign the requester and request their review.
- **GIT-6: Open PRs without asking.** Opening a PR (including for visual changes) doesn't need approval first. Merging does.
- **GIT-7: Don't close open-by-design issues.** Never close an issue that's meant to stay open (trackers, roadmaps, wishlists).

## 5. Testing and evidence

- **TEST-1: Agents run the tests, including e2e.** Before opening or updating a PR, run the typecheck, unit tests and e2e tests yourself.
- **TEST-1a: Quiet by default, full report on demand.** Test output shows only errors and failures by default, never verbose success logs. Every project provides a full-report option (for example `npm run test:report`) that runs everything and writes a complete report the user can read.
- **TEST-2: Screenshots for UI.** Every UI PR includes screenshots of each changed screen, plus a preview build where one exists. Also post the screenshots in the conversation, since private-repo images may not show in the GitHub mobile app.
- **TEST-3: Specs as scenarios.** Write behavior specs as Given/When/Then with stable scenario IDs that link to issues. CI runs them and reports on the run summary.
- **TEST-4: Regression tests.** A bug that only shows in one theme, platform or mode gets a regression test, and visual tests run under every theme.
- **TEST-5: Test data stays hidden.** Data created by automated test runs is marked so the app hides it from real users.
- **TEST-6: One entry point.** Project scripts (npm scripts or equivalent) are the single entry point, and `setup` works on a fresh clone.

## 6. Code and architecture

- **CODE-1: Tuning in config, not code.** Tunable values live in config files (one per system, keys prefixed by the file name), and environment variables override them.
- **CODE-2: Reusable systems.** Structure reusable systems as a pure core plus adapters, data and hooks.
- **CODE-3: One engine, many UIs.** When a product has more than one UI (for example mobile and browser), keep three layers separate:
  - **Engine:** the core logic (game rules, state, domain behavior). One engine, shared by every UI, with no UI code in it.
  - **Commands:** the set of actions a user can take (move, buy, save). Defined once, next to the engine, and the same for every UI.
  - **Presentation and input:** each UI decides how things look and which inputs (touch, keys, clicks) trigger each command. This is the only UI-specific layer.

  Every UI exposes the same features and the same commands, so parity holds by construction. A new feature goes into the engine and commands first, then gets wired into every UI's presentation.

## 7. UI and product

- **UI-1: Mobile first.** For apps with a UI, design for phones first, then desktop. Mobile wins any conflict.
- **UI-2: Only what works.** Show only controls and UI for features that work now. No dead buttons or "coming soon" placeholders.
- **UI-3: Keep the agreed names.** Use the agreed user-facing product name and copy. Internal code names never appear in the UI.

## 8. Assets

- **ASSET-1: Licensed and credited.** Use free/CC0 or properly licensed assets and credit them in a credits file.
- **ASSET-2: Ship only what's used.** Copy only the assets actually used into the repo and size them ahead of time (for example textures up to 512 px). Keep full packs out of the repo.
- **ASSET-3: No improvised placeholders.** If an asset is missing or doesn't match the project's art style, stop and ask instead of improvising one.
- **ASSET-4: Consistent processing.** Run assets of the same kind through the project's normalizing script so they match.

## 9. Releases and operations

- **REL-1: No releases unless asked.** Don't publish tags or releases unless asked. Deploys are manual unless the project says otherwise.
- **REL-2: Changelog per release.** Add a changelog entry once per release, not per task.
- **REL-3: Flag manual steps.** When a change needs a manual step outside the repo (a database migration run by hand, a dashboard setting), say so in the PR and the reply.

## 10. GitHub etiquette

- **GH-1: Sign comments.** Sign every GitHub comment as written by an AI assistant (for example "🤖 Claude (AI assistant)").
- **GH-2: Stay in your repos.** Never post on other people's repositories. Draft upstream issues as plain text for the user to post.

## 11. Decisions

- **DEC-1: Weigh options in order.** Compare options by security first, then UX, cost, maintenance and scaling. Recommend one.

---

## Project settings

Each project's CLAUDE.md should state only what is specific to it, for example:

- Stack, test and build commands, where the design doc lives
- Whether work needs an approved issue before starting
- Test commands, including the full-report option, and where e2e tests can run (cloud or local)
- Whether the UI is mobile-first, the art style, and the asset pipeline
- Deploy target, deploy frequency, and any manual ops steps
- Which model threads and coordinators use
