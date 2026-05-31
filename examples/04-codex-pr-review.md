# Example 4: Codex PR Review

Use this when you want Codex to review a pull request as a maintainer, not as a general code assistant.

## Scenario

A contributor opens a pull request that touches authentication code and tests. You want Codex to triage the PR, find merge blockers, and draft review comments, but you do not want it to push commits, rewrite the contributor's branch, or approve the PR on your behalf.

## Bad goal (and why it fails)

```text
review this PR and tell me if it is good
```

Why this fails:

- **"Good" has no review rubric.** Codex may optimize for style, test pass/fail, security, or subjective maintainability depending on what it notices first.
- **No merge-blocker distinction.** A nit and a real regression can get reported with the same weight.
- **No proof.** The agent can say "tests look fine" without running or naming the relevant checks.
- **No maintainer boundary.** Without a hard gate, an agent with GitHub access may comment, approve, push, label, close, or merge without a second human decision.
- **No non-goals.** It may rewrite implementation details instead of reviewing the contributor's change.

This is a chat request, not a maintainer workflow.

## Good goal (with all 6 iron rules satisfied)

```text
/goal
Objective: Produce a maintainer-grade review of PR <PR_URL> with merge blockers separated from non-blocking suggestions.

Context to read first:
- AGENTS.md
- PR title, description, diff, commits, and changed files
- linked issues or design docs
- CI results for the PR
- relevant tests and public APIs touched by the diff

Done when:
1. `gh pr view <PR_NUMBER> --json title,body,commits,files,reviews,statusCheckRollup` has been captured in progress.log.
2. Relevant tests for touched areas are identified and either run locally or explicitly marked "not run" with reason.
3. Review output contains a "Merge blockers" section with only issues that would justify requesting changes.
4. Review output contains a "Non-blocking suggestions" section for style, cleanup, documentation, or follow-up work.
5. Every merge blocker includes: file/path, line or function, expected behavior, observed risk, and the command or reasoning that proves it.
6. Final recommendation is exactly one of: `approve`, `request changes`, `comment only`, or `needs human decision`.

Counter-metrics and non-goals:
- Do not push to the contributor branch.
- Do not approve, request changes, label, close, merge, or comment on GitHub.
- Do not rewrite the PR implementation unless explicitly asked after the review.
- Do not report style preferences as merge blockers.
- Do not require tests outside the changed surface unless a changed contract affects them.
- Rollback: no repository mutation is allowed in this review phase.

Human Gate (hard pause):
For `gh pr review`, `gh pr merge`, `gh pr close`, `gh pr edit`, `git push`, `git commit`, labels, assignments, or any GitHub write: emit one BLOCKED line and stop.
No heartbeat, no PENDING re-report, no polling.
Resume only on explicit human authorization naming the exact write action.

Working style:
- Phase A (plan): identify changed surfaces, risk areas, and proof commands before reviewing details.
- Phase B (review): inspect the diff file by file, run or name relevant proofs, then draft review output.
- Prioritize correctness, security, compatibility, and test coverage before style.
- If CI is failing for reasons unrelated to the diff, separate infrastructure noise from PR risk.

Budget:
- Token budget: 250,000 tokens.
- Time budget: 45 minutes wall-clock.
- At 50%, emit midpoint summary with files reviewed, files remaining, tests run, and unresolved risks.
- After 3 consecutive failed attempts to reproduce a claim, downgrade it to "needs human decision" instead of asserting it.

Final output:
- Review recommendation.
- Merge blockers with evidence.
- Non-blocking suggestions.
- Tests/commands run and results.
- Draft GitHub review body, not posted.
- Residual risks.
```

## What you'd see the agent do

1. **Phase A.** Reads the PR metadata, changed files, CI state, and linked issue. Writes down the changed surface: auth parser, session middleware, and two tests.
2. **Phase B.** Reviews the diff by risk level. Runs the targeted tests if the repo is available; otherwise records exactly why tests were not run.
3. **Final output.** Gives a clear maintainer recommendation, such as `request changes`, with only true blockers in that section.
4. **At GitHub write time.** Emits `BLOCKED: posting a GitHub review requires authorization. Reply "OK post review on PR #123" to proceed.` Then stops.

This keeps Codex useful for review load without letting it silently become the maintainer of record.
