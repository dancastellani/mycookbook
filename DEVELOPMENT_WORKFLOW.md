# Development workflow

Each task runs two steps, both as sub-agents spawned by the task's top-level agent:

1. Build: develop the feature from its requirements and how the other systems work. Write the tests needed to show it works. Commit the spec changes (the feature's `design.md`, its scenarios in `tests/features/<s>.feature`, other affected docs) with the code, so the diff holds the whole change. Then run `npm run check:changed` and fix what it reports.
2. Review: sees only the changes to be merged: the branch's commits against its merge target for a PR, or the local workspace changes when working locally. No other context (no build notes or conversation). It is the adversarial review (TEST-8): it validates the implementation, focusing on test coverage, and tags each finding `[blocking]` or `[improvement]`. The top-level agent, not the user, picks which findings to act on (overrides WORK-4); blocking ones go back to build. Run a second review only if the first found blocking issues; leave improvements for another round.

The top-level agent decides when to send feedback back to build and when to engage the user. Engage the user only for one-way-door decisions (hard to revert) and requirements or game design decisions.
Branches, PRs and tests before a PR follow `CLAUDE.md` (Rules) and `AGENT_PRACTICES.md` (sections 6 and 7).
