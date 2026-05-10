# Example 1: Minimal Test

The smallest meaningful goal. Use this to verify the skill is installed and active before tackling anything real.

## Scenario

A single test in your auth module is failing in CI. You want an agent to fix it without touching anything else.

## Bad goal (and why it fails)

```
fix the failing test
```

Why this fails:

- **No objective verb with a target.** "Fix" is a verb, but no target. Which test? Which module?
- **No proof.** What command tells the agent the test is fixed? `pnpm test`? `npm test`? `pytest -k login`?
- **No scope.** The agent might "fix" the test by deleting it, by skipping it, by lowering an assertion, or by rewriting half the auth module.
- **No counter-metrics.** Other tests could regress and the agent would still report success.
- **No Human Gate.** If the fix involves a `git push` or a deploy, the agent will either burn tokens waiting or push something you didn't review.
- **No budget.** No stop condition.

This is a wish, not a goal.

## Good goal (with all 6 iron rules satisfied)

```text
/goal
Objective: Fix the failing `tests/auth/login.spec.ts` test without changing the public auth API.

Context to read first:
- AGENTS.md
- src/auth/*.ts
- tests/auth/login.spec.ts
- the most recent CI failure log (paste path)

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

Human Gate (hard pause):
For `git push`, deploy, delete, send, publish: emit one BLOCKED line and stop.
No heartbeat, no PENDING re-report, no polling.
Resume only on explicit human authorization that names the action.

Working style:
- Phase A (plan): produce PLAN.md with file-level scope before any code edit.
- Phase B (execute): one focused change at a time. Rerun the failing test after each change. Update progress.log.
- No batch edits across unrelated areas.
- No speculative refactors.

Budget:
- Token budget: 200,000 tokens.
- Time budget: 1 hour wall-clock.
- At 50% of either budget, emit midpoint summary and pause.
- After 3 consecutive failed attempts on the same sub-step, escalate.

Final output: branch, PLAN.md, progress.log, root cause one-liner, before/after test count, remaining risks.
```

## What you'd see the agent do

1. **Phase A.** Reads `tests/auth/login.spec.ts`, the CI failure log, and `src/auth/*.ts`. Writes `PLAN.md` listing: the suspected root cause, the file(s) to change, the smallest change that would plausibly pass the test, the rerun command. Pauses for review (or proceeds if you've pre-authorized).
2. **Phase B.** Makes the smallest change. Reruns `pnpm test tests/auth/login.spec.ts`. If it passes, reruns `pnpm test` to check for regressions. Updates `progress.log` with checkpoint, evidence, next step.
3. **Final output.** Branch ready for PR. PLAN.md and progress.log committed. PR description includes root cause one-liner ("the test relied on a fixture deleted in commit X") and why the fix is non-regressive ("changed only the fixture, no API or implementation touched").
4. **At git push time.** Emits exactly one `BLOCKED: git push to origin/feature/fix-login-test requires authorization. Reply "OK push" to proceed.` Then stops. No re-report, no heartbeat.

Approximate token cost: 30,000 - 80,000 tokens for a real fix. Compare to "fix the failing test" — which on a bad day burns until you notice.
