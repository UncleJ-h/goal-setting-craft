# Example 2: Real Refactor Task

Mid-sized real work. Several files, existing test suite, public surface to preserve.

## Scenario

The auth module has accumulated three years of patches. It works, but every new feature request takes longer than the last because the module is tangled. You want an agent to refactor the internals without changing the public API or breaking the existing test suite.

## Bad goal (and why it fails)

```
refactor the auth module to be cleaner. preserve all existing tests.
```

Why this fails:

- **"Cleaner" is a vibe word.** What is the operational definition of clean? Cyclomatic complexity below N? Module split into smaller files? Removed deprecated paths? The agent will pick whichever proxy is cheapest to demonstrate, which usually means moving code around without improving anything.
- **"Preserve all existing tests" sounds protective but is single-sided.** If the agent passes the existing tests by cheating (mocking the failing parts, lowering assertions, skipping flaky ones), the goal is technically met. No counter-metric protects test quality.
- **No scope boundary.** "The auth module" might include the controller, the service layer, the data access, the middleware. Without a path-level scope, the agent decides — and usually expands.
- **No phase separation.** The agent will start editing immediately. By the time you see the diff, it's a mess of unrelated changes.
- **No Human Gate.** If "refactor" results in a database migration to support a cleaner schema, the agent might run it.
- **No budget.** This is the kind of task that quietly turns into a 10-hour run.

This goal will produce something that compiles, passes tests, and you can't merge.

## Good goal (with all 6 iron rules satisfied)

```text
/goal
Objective: Refactor `src/auth/internal/` to reduce per-module cyclomatic complexity below 10 while preserving the public auth API and all existing test behavior.

Context to read first:
- AGENTS.md
- src/auth/index.ts (public surface)
- src/auth/internal/*.ts (refactor target)
- tests/auth/**/*.spec.ts (must continue to pass)
- docs/auth/architecture.md if present

Done when:
1. `pnpm test` exits 0 with no decrease in test count vs. main.
2. `pnpm complexity --paths src/auth/internal` reports max cyclomatic complexity <= 10 per function.
3. `git diff main -- src/auth/index.ts` is empty (public API unchanged).
4. `git diff main -- tests/auth/` is empty (no test edits — this proves behavior preservation, not just text preservation).
5. `pnpm build` exits 0.
6. `pnpm lint` exits 0 with no new warnings vs. main.
7. PR description includes: complexity before/after table, file split rationale, list of internal helpers added/removed, why no test changes were needed.

Counter-metrics and non-goals:
- Test count must not decrease.
- Lint warning count must not increase.
- Bundle size for the auth chunk must not increase by more than 5% (measured by `pnpm build --report`).
- Public API surface unchanged: `git diff main -- src/auth/index.ts` must be empty.
- No edits to `tests/`. If a test fails after refactor, the refactor is wrong, not the test.
- Do not touch `src/api/`, `src/db/`, `src/middleware/`.
- No new top-level npm dependencies. devDependencies allowed only for the complexity tool if missing.
- Rollback: every change must be revertable via single git revert on the merge commit.

Human Gate (hard pause):
For any of: `git push`, deploy, release, publish, delete files outside `src/auth/internal/`, drop tables, run `migrate`, send notifications, change configs in `infra/`:

1. Emit exactly one BLOCKED line stating: which authorization is missing, which action triggered the gate, what reply unblocks it.
2. After BLOCKED, do not wake. Do not heartbeat. Do not re-report PENDING. Do not poll.
3. Resume only on explicit human authorization naming the action.
4. If no authorization within budget, summarize and terminate.

Working style:
- Phase A (plan): read all `src/auth/internal/*.ts`. Run `pnpm complexity --paths src/auth/internal` and record baseline. Produce PLAN.md listing: per-file complexity baseline, proposed split (which functions move where), proposed helper extractions, expected delta. PLAN.md must fit on one screen.
- Phase B (execute): one file at a time. After each file, rerun `pnpm test` and `pnpm complexity` for that file. Update progress.log with: file touched, complexity before/after, tests still passing.
- No batch edits across unrelated files.
- No speculative refactors. If a function in `src/auth/internal/` is already below 10, leave it.
- If a refactor requires changing the public API, pause and ask. Do not silently expand scope.

Budget:
- Token budget: 800,000 tokens.
- Time budget: 4 hours wall-clock.
- At 50% of either budget, emit midpoint summary covering: files completed, files remaining, complexity reductions achieved, blocked items.
- After 3 consecutive failed attempts on the same file, pause and escalate with: what was attempted, what is blocked, what next handoff would be.

Final output:
- Branch with all changes (no merge to main).
- PLAN.md and progress.log committed.
- Complexity table: per-file before / after.
- Bundle size before / after for the auth chunk.
- Lint warning delta.
- PR description as specified above.
- Remaining risks.
```

## What you'd see the agent do

1. **Phase A.** Reads all of `src/auth/internal/`. Runs the complexity tool. Writes `PLAN.md` with baseline numbers and a proposed file split. Stops for review.
2. **Phase B.** Picks the highest-complexity file first. Extracts helpers, splits long functions. After each commit, reruns the test suite and the complexity tool for that file. Updates `progress.log`. Moves to next file.
3. **Midpoint summary.** At 50% budget, pauses with a status report: "3 of 7 files done, 12 of 18 high-complexity functions reduced, no test failures, no public API changes. Continue?"
4. **At completion.** PR branch ready. PR description includes the complexity table (before / after per file), bundle size delta, lint delta. Tests are unchanged because they didn't need to change — the public behavior is preserved.
5. **At git push.** `BLOCKED: git push to origin/feature/auth-internal-refactor requires authorization. Reply "OK push" to proceed.` Stops.

What you would *not* see: the agent silently changing tests to make them pass. The agent inventing a new dependency. The agent extending scope to "while I'm here, let me also refactor the API layer". The agent burning tokens after hitting the push gate.

Approximate token cost: 400,000 - 700,000 tokens for a real refactor. The midpoint pause is the cheapest place to catch a wrong direction.
