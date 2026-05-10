# Goal Template (English)

Use this template as the rendering target of the authoring workflow's Step 5. Substitute the bracketed sections with content produced in Steps 1-4. Keep all section headers; they are load-bearing for the agent reading the goal back on each wake.

## Template

```text
/goal
Objective: [one declarative sentence with one verb of change; no vibe words]

Context to read first:
- [path to AGENTS.md or repo operating manual]
- [path to PLAN.md if one exists]
- [paths to specific source files relevant to the objective]
- [paths to test files relevant to the objective]
- [paths to logs, error reports, or prior-run artifacts]
- [external docs URLs only if essential; prefer in-repo refs]

Done when (proofs, not aspirations):
1. [Tier 1 KR: a command + expected exit code, e.g. `pnpm test` exits 0]
2. [Tier 1 KR: a metric + threshold + measurement source]
3. [Tier 1 KR: an artifact existence + content check]
4. [Optional Tier 2 KR: judge-style eval with named rubric and threshold; flag as JUDGE-PENDING if requires human review]
5. [Final verification command that ties everything together, e.g. `make verify` exits 0]
6. [Required final report format: list of changed files, commands run, before/after metrics, screenshots if applicable]

Counter-metrics and non-goals:
- [Counter-metric: a quantity that must not get worse — test count, performance floor, accessibility score, error rate, public API surface]
- [Counter-metric: another, if applicable]
- Non-goal: do not change [public API / schema / UX surface / dependency policy / security posture]
- Non-goal: do not touch [files or directories outside scope]
- Non-goal: keep [rollback path / compatibility / test count / performance floor]
- Rollback: every change must be revertable via single git revert on the merge commit. No history rewrites. No force pushes.

Human Gate (hard pause):
For any of the following actions — `git push`, deploy to any environment, release, publish, delete files, drop tables, run `rm -rf`, run `migrate down`, send emails, send DMs, post announcements, change DNS, rotate secrets, purchase or pay for services:

1. Emit exactly one BLOCKED status line stating: which authorization is missing, which action triggered the gate, and what concrete reply would unblock it (example: "OK push to origin/feature/X").
2. After emitting BLOCKED, do not wake. Do not heartbeat. Do not re-report PENDING. Do not poll for state changes.
3. Resume only on an explicit human authorization message that names the action.
4. If no authorization arrives within budget, emit a final summary (progress, remaining blockers, recommended next handoff) and terminate the run cleanly.

Working style:
- Phase A (plan): produce PLAN.md before any code edit. PLAN.md must list the smallest change set that could plausibly meet Done conditions, with file-level scope.
- Phase B (execute): one focused change at a time. After each change, rerun the relevant proof from Done. Update progress.log with checkpoint, evidence, and next step.
- No batch edits across unrelated areas.
- No speculative refactors.
- If two success criteria conflict, pause and ask. Do not pick one and bury the conflict.
- If achieving the objective requires changing something outside the declared scope, pause and ask. Do not expand silently.

Budget:
- Token budget: [N tokens] for the full run.
- Time budget: [M hours] wall-clock.
- At 50% of either budget, pause and emit a midpoint summary covering: completed Done items, in-progress Done items, blocked Done items, recommended next handoff. Resume only on explicit user reply.
- After 3 consecutive failed attempts on the same sub-step, pause and escalate with the same triple (what was attempted, what is blocked, what the next best handoff would be).

Final output:
- Branch with all changes (no merge to main).
- PLAN.md (Phase A artifact).
- progress.log (Phase B trace).
- Before/after numbers for every metric KR.
- Screenshots, if applicable, at declared viewport sizes.
- Deploy URL and deploy log link, if applicable.
- Remaining risks.
```

## Filling Notes

- The objective sentence should pass the verb test: one verb of change, naming the system being changed and the desired end state. Examples: "Ship a redesigned marketing site for example.com that meets a defined production quality bar and deploys successfully to staging." "Refactor the auth module so all `tests/auth/*.spec.ts` pass without changes to the public auth API." "Migrate the user-events table to the new schema while preserving row counts and downstream consumer compatibility."
- "Done when" entries should outnumber objective sentences by a factor of five or more. If you have one objective and three KRs, you are probably under-specified.
- Counter-metrics are mandatory. If you cannot name what should not get worse, the goal is not finished.
- Human Gate clause is mandatory whenever the run could touch any of the listed actions. When in doubt, include it.
- Budget is mandatory. A run without a budget is unsafe to leave unattended.

## Anti-Patterns To Refuse

- Vibe adjectives in the objective sentence ("premium", "world-class", "modern", "high-end"). Translate to KRs or remove.
- Multiple verbs of change in the objective sentence. Pick one; demote the rest.
- KRs without a verifiable signal. "Tests should pass" without naming which tests is not a KR.
- Goals without counter-metrics. The agent will Goodhart the visible metric.
- Goals without Human Gate when the actions list is in play. This is the failure mode that burned 8.4M tokens in 2026-05-09.
- Goals without budget. A run with no stop condition is a runaway.

## Minimal Viable Goal

Even at the smallest scale, the template still applies. A minimal viable goal looks like this:

```text
/goal
Objective: Fix the failing `tests/auth/login.spec.ts` test without changing the public auth API.

Context to read first:
- AGENTS.md
- src/auth/*.ts
- tests/auth/login.spec.ts
- the most recent CI failure log

Done when:
1. `pnpm test tests/auth/login.spec.ts` exits 0.
2. `pnpm test` exits 0 with no decrease in test count vs. main.
3. `git diff main -- src/auth/index.ts` is empty (public auth API unchanged).
4. PR description includes: changed files, root cause one-liner, why this fix doesn't regress other tests.

Counter-metrics and non-goals:
- Existing test count must not decrease.
- No new top-level npm dependencies.
- Do not touch `src/api/`, `src/db/`.
- Rollback: revertable via single git revert.

Human Gate:
For `git push`, deploy, delete, send, publish: emit one BLOCKED line and stop. No heartbeat, no PENDING re-report. Resume only on explicit authorization.

Working style:
- Plan first (PLAN.md with file-level scope), execute second.
- One focused change at a time. Rerun the failing test after each change.

Budget:
- Token budget: 200,000 tokens.
- Time budget: 1 hour.
- At 50%, emit midpoint summary and pause.
- After 3 consecutive failed attempts, escalate.

Final output: branch, PLAN.md, progress.log, root cause one-liner, remaining risks.
```

This is the floor. Anything smaller does not need a goal; it needs a single prompt.

## One-Line Summary

The template is a contract. Every section is load-bearing. Skip a section and you are back in 8.4M-token territory.
