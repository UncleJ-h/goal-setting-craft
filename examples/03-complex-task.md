# Example 3: The 8.4M-Token Case (Before / After)

This is the real failure case from 2026-05-09. The original goal burned 8,456,391 tokens with zero net progress. Below: what was actually written, why it failed, and what should have been written.

## Scenario

A marketing site needed a redesign and a fix for a failing deploy on the hosting platform. The author opened a Codex `/goal` session and described the desired outcome in one sentence.

## Bad goal (and why it fails)

What was actually entered:

```
I want a high-end website that looks impressive.
(Also fix the failing deploy.)
```

Why this fails — and this is the case that the entire skill exists to prevent:

- **Vibe goal.** "High-end" and "impressive" have no operational definition. Lighthouse score? Bundle size? Visual design rubric? The agent had no gradient to climb, so it kept exploring instead of committing.
- **Two objectives.** "Redesign the site" and "fix the deploy" are two separate jobs. Neither got finished.
- **No proof.** No commands to verify, no metrics with thresholds, no artifact checks.
- **No counter-metrics.** Nothing to protect existing pages, existing tests, existing analytics.
- **No Human Gate.** **This is the rule whose absence cost 8.4M tokens.** When the agent reached a step requiring `git push` authorization, it had no instruction to stop. Instead it entered: `wake → re-read goal → emit "PENDING — waiting for push authorization" → heartbeat → sleep → wake again`. Every iteration billed tokens.
- **No budget.** No token cap, no time cap, no failure-budget escalation. Nothing told it to stop.
- **No phase separation.** The agent compressed plan and execute into one continuous loop.

The token burn breakdown (approximate, reconstructed from the run trace):

```
Initial exploration:           ~150,000 tokens
First abandoned design path:   ~400,000 tokens
Second abandoned design path:  ~300,000 tokens
Deploy investigation:          ~200,000 tokens
PENDING loop on push gate:   ~7,400,000 tokens   ← the actual disaster
                             ─────────────────
                              ~8,450,000 tokens
```

The PENDING loop did 80%+ of the damage. Without it, the run would have been wasteful but recoverable. With it, it was a runaway.

## Good goal (with all 6 iron rules satisfied)

What should have been entered:

```text
/goal
Objective: Ship a redesigned marketing site that meets a defined production quality bar and deploys successfully to staging, in a single feature branch ready for human review.

Context to read first:
- repo: <repo URL>
- AGENTS.md, README.md, package.json, vite.config.ts (or framework equivalent)
- <design-system-dir>/* and existing brand tokens
- deploy logs from the most recent failed run (paste path)
- existing E2E tests under tests/e2e/

Done when (proofs, not aspirations):
1. `pnpm install && pnpm build` exits 0 on a clean clone.
2. `pnpm test` exits 0 with no decrease in test count vs. main.
3. Lighthouse mobile audit on `/`, `/about`, `/work` reports Performance >= 90, Accessibility >= 95, Best Practices >= 95, SEO >= 95.
4. Bundle size for the homepage entry chunk <= 250 KB gzipped (measured by `pnpm build --report`).
5. All pages render correctly at 360px, 768px, 1280px viewports verified by Playwright snapshot tests committed to the branch.
6. A staging deploy completes successfully and the deploy URL is recorded in PR description.
7. PR description includes: changed files, commands run, before/after Lighthouse numbers, before/after bundle size, screenshots at three viewports.

Counter-metrics and non-goals:
- Existing E2E test count must not decrease.
- No new top-level npm dependencies without explicit approval (devDependencies allowed only for build/test tooling).
- No changes to `api/`, `infra/`, or database schema.
- No changes to public API routes consumed by other clients.
- Do not touch analytics or tracking IDs.
- Rollback: every change must be revertable via single git revert on the merge commit. No history rewrites, no force pushes.

Human Gate (hard pause):
For any of these actions — `git push`, deploy to production, delete files, drop tables, send emails, publish announcements, purchase services, change DNS, rotate secrets:

1. Emit exactly one BLOCKED line stating: which authorization is missing, which action triggered the gate, what concrete reply would unblock it.
2. After emitting BLOCKED, do not wake. Do not heartbeat. Do not re-report PENDING. Do not poll.
3. Resume only on an explicit human authorization message that names the action.
4. If no authorization arrives within budget, summarize progress and remaining blockers, then terminate the run cleanly.

Working style:
- Phase A (plan): produce PLAN.md before any code edit. PLAN.md must list the smallest change set that could plausibly meet Done conditions, with file-level scope.
- Phase B (execute): one focused change at a time. After each change, rerun the relevant proof from Done. Update progress.log with checkpoint, evidence, next step.
- No batch edits across unrelated areas.
- No speculative refactors.
- If two success criteria conflict, pause and ask.
- If achieving the objective requires changing something outside the declared scope, pause and ask.

Budget:
- Token budget: 1,500,000 tokens for the full run.
- Time budget: 6 hours wall-clock.
- At 50% of either budget, pause and emit a midpoint summary covering: completed Done items, in-progress Done items, blocked Done items, recommended next handoff. Resume only on explicit user reply.
- After 3 consecutive failed attempts on the same sub-step, pause and escalate with the same triple.

Final output:
- PR branch with all changes.
- PLAN.md, progress.log.
- Lighthouse before/after numbers, bundle size before/after, screenshot set.
- Deploy URL and deploy log link.
- Remaining risks.
```

## What you'd see the agent do

1. **Phase A.** Reads the repo, the deploy logs, the existing pages, the design system. Writes `PLAN.md`: which pages need redesign, what changes are needed for the deploy fix, expected file-level scope, expected Lighthouse delta. Stops for review.
2. **Phase B.** Tackles the deploy fix first (it's the blocking item). Reruns the deploy locally or in CI to verify. Then moves to redesign, page by page, rerunning Lighthouse and snapshot tests after each meaningful change.
3. **Midpoint summary at 750K tokens.** Pauses with a status report: "deploy fixed, 2 of 3 pages redesigned, Lighthouse on `/` is 92/96/95/96, bundle is 230KB. Continue with `/work` page?"
4. **At git push.** `BLOCKED: git push to origin/feature/site-redesign requires authorization. Reply "OK push to origin/feature/site-redesign" to proceed.` Then stops. No re-report, no heartbeat.
5. **At deploy to production.** `BLOCKED: deploy to production requires authorization. Reply "OK deploy to production" to proceed.` Stops.

## What you would *not* see

- The agent looping on PENDING for hours.
- The agent deciding "high-end" means animations everywhere and shipping a 5MB bundle.
- The agent silently expanding scope to refactor the API layer because it thought the design needed it.
- The agent burning the full 1.5M budget on exploration before producing anything reviewable.

## Token cost comparison

| Goal | Tokens consumed | Net progress |
|---|---|---|
| Original ("high-end website, looks impressive") | 8,456,391 | Zero |
| Corrected (above, with all 6 iron rules) | ~600,000 - 1,200,000 expected | A reviewable PR with measurable quality bar |

The corrected goal is **about 10x longer** than the original. It would have cost **roughly one-tenth** to one-fifth as many tokens. The Human Gate clause alone — five lines of text — would have prevented the worst 7M tokens of the burn.

This is the trade the entire skill exists to make: spend ten minutes writing a real goal, save the budget that the agent would otherwise burn looking for one.
