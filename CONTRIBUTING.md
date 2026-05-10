# Contributing to goal-setting-craft

Short version: PRs welcome, issues welcome, the bar is "did this catch a real failure mode that the current skill misses".

## What I'm looking for

The skill is built around real failure modes (the 8.4M-token incident, vibe goals, scope creep, Goodhart). The most valuable contributions are:

1. **A new failure mode** with a real or representative example. Open a PR adding it to `references/failure-modes.md` with the same template the existing entries use (Symptom / Root cause / Mitigation / Diagnostic).
2. **A new iron rule** if you can show the existing six don't cover something material. Iron rules are non-negotiable and fundamental — bar is high.
3. **Runtime portability work.** OpenClaw section is PARTIAL; Cursor is PARTIAL. If you ship the discipline natively for another runtime, PR the wrapper.
4. **Better validation.** `scripts/validate-goal.md` is a checklist today. A heuristic Node or Python script that can flag obvious violations would be welcome (do not over-engineer — the validation is semantic, not syntactic).
5. **Examples in real domains** I haven't covered (data migrations, ML training runs, content workflows, infrastructure changes). Add to `examples/` following the existing format (Scenario / Bad goal / Good goal / What you'd see the agent do).

## What I'm not looking for

- Renaming things to fit a different style preference.
- Adding LangChain / LangGraph / framework-specific abstractions to the core skill — the skill is intentionally framework-agnostic.
- Loosening the iron rules. If your goal authoring practice routinely skips one, the skill is doing its job by friction.
- Marketing copy in the README.

## House rules

- Markdown only. No build step, no JS dependencies, no compile.
- Every claim with a source. Academic anchors get cited; failure modes get a real or representative example.
- Keep file sizes reasonable. If a reference file grows past ~500 lines, split it.
- No private paths, no internal codenames, no production data in PRs.
- Tone matches the existing files: matter-of-fact, opinionated, no exclamation points.

## How to PR

1. Fork.
2. Make the change in a feature branch.
3. Open the PR with: what changed, why, which failure mode or runtime it addresses.
4. If you're adding a failure mode or example, link to the real or representative case (sanitize as needed).

I'll review when I can. If a PR sits untouched for more than two weeks, ping me.

## Issues

- **Bug**: a check in `validate-goal.md` is wrong, a citation is broken, a template is malformed. Fast fix.
- **Failure mode I missed**: open the issue with Symptom / Root cause / what would have prevented it. I'll either accept the framing and ask for a PR, or push back with rationale.
- **Runtime question**: open the issue tagged with the runtime. I'll answer based on what I know; portability work for runtimes I don't use day-to-day will need a contributor who does.

## License

By contributing, you agree your contribution is licensed under MIT, same as the rest of the repo.
