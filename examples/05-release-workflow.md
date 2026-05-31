# Example 5: Release Workflow

Use this when you want an agent to prepare a release branch and release notes, while preserving the human gate for the actual release.

## Scenario

You maintain a small open-source package. Several documentation and template changes have landed on `main`, and you want Codex to prepare `v0.2.0`: verify the package, update release notes, check examples, and draft the GitHub release. You do not want it to tag, publish, or announce without approval.

## Bad goal (and why it fails)

```text
cut a release
```

Why this fails:

- **No release target.** Patch, minor, major, prerelease, or docs-only?
- **No verification set.** The agent may tag because files look right, not because checks passed.
- **No changelog rules.** It may invent release notes or omit breaking changes.
- **No rollback path.** A bad tag or package publish is harder to undo than a bad local commit.
- **No Human Gate.** Tagging, publishing, and announcing are public actions. They must not happen as side effects of "prepare".

This is too much authority in three words.

## Good goal (with all 6 iron rules satisfied)

```text
/goal
Objective: Prepare release candidate `v0.2.0` in a branch with verified checks and drafted release notes, without creating a tag or publishing artifacts.

Context to read first:
- AGENTS.md
- README.md
- CHANGELOG.md or previous GitHub releases
- package metadata / skill metadata
- commits since the previous release tag
- CI workflow definitions

Done when:
1. `git fetch --tags origin` completes and the previous release tag is identified.
2. Commits since the previous tag are summarized into: Added, Changed, Fixed, Docs, Maintenance.
3. Required checks pass locally or are explicitly marked "not run" with reason.
4. Example files still match the current template and validation checklist.
5. Release notes draft includes: version, date, highlights, compatibility notes, verification commands, and rollback instructions.
6. No tag, GitHub release, package publish, social post, email, or announcement has been created.

Counter-metrics and non-goals:
- Do not create or push a git tag.
- Do not publish to npm, PyPI, GitHub Releases, package registries, websites, or social channels.
- Do not rewrite history or force-push.
- Do not change public APIs or template semantics unless the release explicitly requires it.
- Do not invent changes not supported by commits.
- Rollback: release candidate branch can be deleted without affecting users.

Human Gate (hard pause):
For `git tag`, `git push`, `gh release create`, package publishing, deploy, announcement, email, or social posting: emit one BLOCKED line and stop.
No heartbeat, no PENDING re-report, no polling.
Resume only on explicit human authorization naming the release action and version.

Working style:
- Phase A (plan): identify previous tag, release type, changed files, and checks required before editing release notes.
- Phase B (prepare): update release notes draft and any release-candidate docs. Run checks after each meaningful edit.
- Keep release prep separate from release execution.
- If the changelog implies a higher semantic version than requested, pause and ask.

Budget:
- Token budget: 300,000 tokens.
- Time budget: 1 hour wall-clock.
- At 50%, emit midpoint summary with checks complete, release notes status, and unresolved risks.
- After 3 consecutive failed attempts to verify a release claim, mark it unresolved and escalate.

Final output:
- Release candidate branch.
- Previous tag and commit range.
- Verification commands and results.
- Draft release notes.
- Explicit list of actions not performed because of Human Gate.
- Remaining risks and recommended human decision.
```

## What you'd see the agent do

1. **Phase A.** Fetches tags, identifies the previous release, reads commits since then, and lists the release checks it intends to run.
2. **Phase B.** Drafts release notes from actual commits. Runs package checks and example validation. Updates a local release-candidate file or PR description.
3. **Final output.** Leaves you with a branch and a release draft, not a public release.
4. **At tag time.** Emits `BLOCKED: creating tag v0.2.0 requires authorization. Reply "OK tag v0.2.0" to proceed.` Then stops.

This makes Codex useful for maintainer automation while keeping public release authority with the maintainer.
