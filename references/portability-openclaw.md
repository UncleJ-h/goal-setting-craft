# Portability Assessment: OpenClaw

> **Disclaimer**: The OpenClaw integration notes below are based on publicly available OpenClaw documentation and a partial portability assessment. They have not been independently verified against the latest OpenClaw release. If you operate OpenClaw in production, validate against the current OpenClaw API surface before relying on these instructions.

This file evaluates whether `goal-setting-craft` is portable to OpenClaw without modification, with partial modification, or not at all. The judgment is presented up front, then justified.

## Judgment: PARTIAL

The skill's authoring discipline (six iron rules, five-step workflow, KR-as-proof, counter-metrics, plan-first) is fully portable. The runtime mechanics (Codex `/goal` persistence, token accounting, `/goal pause|resume|clear`) are not directly portable; OpenClaw uses a different runtime model. The Human Gate clause is portable in spirit but requires re-targeting to OpenClaw's specific authorization vocabulary and workspace boundaries.

The skill should ship for OpenClaw with a thin wrapper that:

1. Reuses `SKILL.md` body, references, and templates verbatim.
2. Replaces Codex-specific runtime references (`/goal`, `/goal pause`) in `codex-goal-mechanics.md` with an OpenClaw equivalent or a layered stub.
3. Adapts the Human Gate verb list to include OpenClaw-specific actions (workspace mutations, claw-tool invocations that touch external systems, `claw run` of dangerous shell commands).

Concretely: estimated 80% of content portable verbatim, 15% portable with minor terminology adjustment, 5% requires OpenClaw-specific replacement.

## What Is Portable Verbatim

These chunks of the skill require no change to ship for OpenClaw:

- The six iron rules, in full. OpenClaw, like Codex, gives an agent a long-running task surface; the rules apply identically.
- The five-step authoring workflow (intent extraction, proof translation, guardrail population, human gate and budget, render). The workflow is runtime-agnostic.
- `references/theory-okr-and-goal-setting.md` in full. The Locke-Latham, Google re:Work, and Goals Gone Wild material does not depend on the runtime.
- `references/reward-engineering.md` in full. Tier 1 / Tier 2 / Tier 3 KR design and Goodhart-resistance discipline is runtime-agnostic.
- `references/failure-modes.md` in full. Every failure mode catalogued there can occur on OpenClaw with the same root causes; only the names of the runtime APIs change.
- The English and Chinese goal templates, with one cosmetic change: replace the `/goal` slash-command line with whatever invocation OpenClaw uses (in current OpenClaw deployments the equivalent is filing a task into the workspace's task queue via `claw task add` or the SDK).

## What Requires Adjustment

These chunks need OpenClaw-specific updates:

- `references/codex-goal-mechanics.md` is Codex-specific. For OpenClaw, the equivalent file would document:
  - Task persistence in the workspace state store (where the OpenClaw equivalent of "thread goal" lives).
  - Token budget accounting and the OpenClaw configuration that exposes consumption.
  - The OpenClaw lifecycle hooks corresponding to `pause`, `resume`, and `clear`. In current OpenClaw, the equivalents are workspace task-state transitions plus the supervisor's interrupt API.
  - The compaction or context-eviction model used by OpenClaw, which is not identical to Codex's. The portable rule (write self-contained goal blocks) still applies.
- The Human Gate verb list. In Codex, the high-risk verbs are git/deploy-flavored: `push`, `deploy`, `release`, `publish`, `delete`, `migrate down`, etc. In OpenClaw, the high-risk surface includes those plus claw-specific actions:
  - Workspace deletion and rotation.
  - External integrations triggered by claw tools (Slack/email/Discord posting, public publish, payment).
  - Cross-workspace mutations and parent-supervisor communications.
  - `claw run` of shell commands that touch the host filesystem outside the workspace boundary.
- The budget defaults. OpenClaw runs in a different cost regime; defaults that make sense in Codex (1.5M tokens, 6 hours wall-clock) may need adjusting for typical OpenClaw deployments. The mechanism (set a number, escalate at 50%) is portable; the numbers are not.

## What Is Not Portable

A small set of items rely on Codex-specific guarantees and cannot be carried over:

- The phrase "the runtime re-injects the goal after compaction" depends on Codex's documented compaction behavior. OpenClaw's eviction model differs; the analogous phrase needs to be verified against OpenClaw's actual behavior, not assumed.
- References to specific Codex CLI commands (`/goal`, `/plan`, `/experimental`, `codex features enable goals`) and config paths (`~/.codex/config.toml`) need replacement with the OpenClaw equivalents in any docs that ship for OpenClaw.
- The `AGENTS.md` convention, which Codex documents as the durable repository operating manual, has a corresponding-but-not-identical convention in OpenClaw. The portable principle (durable repo-level operating manual reduces per-wake exploration cost) survives; the file name may differ.

## Recommended Shipping Path

If shipping this skill for OpenClaw:

1. Copy `~/.claude/skills/goal-setting-craft/` to the OpenClaw skill location (`<project>/openclaw/skills/goal-setting-craft/` or the equivalent).
2. Keep `SKILL.md`, `references/theory-okr-and-goal-setting.md`, `references/reward-engineering.md`, `references/failure-modes.md`, and both templates verbatim.
3. Replace `references/codex-goal-mechanics.md` with `references/openclaw-task-mechanics.md` documenting OpenClaw's persistence, budget, and lifecycle. The other four references can cite `openclaw-task-mechanics.md` instead of `codex-goal-mechanics.md` via a one-line search-and-replace.
4. Update the Human Gate verb list in templates with the OpenClaw-specific high-risk surface listed above.
5. Run a smoke test: take a representative OpenClaw task that previously caused budget burn (or fabricate one), apply the skill's authoring workflow, confirm the resulting task carries Iron Rule 4 enforcement.

## Why The Verdict Is PARTIAL Not FULL

A FULL portability verdict would require that every line of every file run unchanged on OpenClaw. That is not true: `codex-goal-mechanics.md` and the slash-command lines in templates are visibly Codex-specific.

A NO verdict would mean the skill's design is bound to Codex semantics that OpenClaw lacks. That is not true either: the iron rules, the workflow, the KR discipline, and the failure modes are runtime-agnostic. They apply equally to any agent runtime that exposes a long-running task surface with persistence and a budget.

PARTIAL is the honest answer: the conceptual core moves cleanly; the runtime adapter does not.

## Open Questions For OpenClaw

If a future iteration of this skill targets OpenClaw natively, the following should be resolved:

- Does OpenClaw expose a documented equivalent to Codex's `tokenBudget` and `tokensUsed` fields per task? If so, the budget rules port directly. If not, the budget rules become stricter (the goal author must specify rather than rely on runtime visibility).
- Does OpenClaw provide a first-class "pause and ask" primitive, or does the agent have to encode its own pause via task-state transitions? The Human Gate clause is more reliable when the runtime provides a pause primitive.
- How does OpenClaw handle compaction or context eviction on long-running tasks? The "self-contained goal block" rule applies regardless, but the specific failure modes (8. Compaction Drift) need re-verification.
- What is the OpenClaw equivalent of `AGENTS.md`? If there is no convention, the portable advice "keep a durable repo-level operating manual" still applies but needs a target file name.

## Portability Score Card

For maintainers and reviewers, the per-file portability assessment:

| Asset | Portable? | Effort To Port |
|---|---|---|
| `SKILL.md` body (six iron rules, five-step workflow) | YES | None |
| `references/theory-okr-and-goal-setting.md` | YES | None |
| `references/reward-engineering.md` | YES | None |
| `references/failure-modes.md` | YES | None |
| `references/portability-openclaw.md` | N/A (this file is the assessment) | None |
| `references/codex-goal-mechanics.md` | NO — requires rewrite | Medium (2-4 hours of OpenClaw research) |
| `references/templates/goal-template-en.md` | YES with cosmetic edits | Low (one-line replace) |
| `references/templates/goal-template-cn.md` | YES with cosmetic edits | Low (one-line replace) |
| `scripts/validate-goal.md` | YES | None |
| Codex `.toml` invocation manifest | NO (Codex-specific format) | Low (write OpenClaw equivalent if applicable) |

Aggregate: 8 of 10 assets fully portable; 2 require runtime-specific replacement; total effort to ship a clean OpenClaw projection is in the order of half a day, dominated by the OpenClaw mechanics file.

## Risk Note

A naive port that reuses the Codex mechanics file unchanged would not be a correctness failure (the iron rules still hold), but would mislead users about which runtime APIs they have. Specifically, instructions to use `/goal pause` would not work in OpenClaw; users would assume a runtime affordance that does not exist. This is why the assessment is PARTIAL: the discipline is sound, but the docs need a runtime-specific layer.

The acceptable forms of OpenClaw projection are therefore:

1. **Full port**: rewrite `codex-goal-mechanics.md` as `openclaw-task-mechanics.md`, update template slash-commands, update Human Gate verb list. Recommended when OpenClaw is a primary deployment target.
2. **Discipline-only port**: keep the iron rules, references, and templates; remove the Codex-specific mechanics file entirely; document in the SKILL.md preamble that this projection covers discipline only and runtime-specific behavior must be confirmed by reading OpenClaw docs. Acceptable for users who already know OpenClaw.
3. **Skip**: do not project at all if OpenClaw users have no need for goal authoring discipline beyond what they already have. Not recommended; the iron rules apply universally.

## One-Line Summary

The skill's discipline is portable; the skill's runtime references are not. Ship the iron rules and references unchanged; rewrite the Codex mechanics file and re-target the Human Gate verb list.
