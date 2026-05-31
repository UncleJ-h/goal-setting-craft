# Codex for Open Source Evidence

This document is a concise evidence packet for maintainers, reviewers, and grant/application forms that need to understand why `goal-setting-craft` exists and how it relates to Codex maintenance workflows.

## Project

`goal-setting-craft` is an MIT-licensed Skill for authoring verifiable goals for AI coding agents, especially Codex `/goal` runs and other long-running autonomous software-maintenance tasks.

The project was created after a real Codex `/goal` failure case where a missing human-gate clause caused a run to repeatedly wake, re-read state, and re-report a waiting condition while consuming 8,456,391 tokens without making progress. The skill turns that failure mode into reusable open-source maintenance discipline.

## Maintainer Role

Primary maintainer: [UncleJ-h](https://github.com/UncleJ-h)

Maintainer responsibilities:

- Maintain `SKILL.md`, the runtime-facing skill contract.
- Maintain `scripts/validate-goal.md`, the pre-flight checklist used before running long tasks.
- Review incoming failure-mode reports and convert accepted cases into examples, checklist items, or reference notes.
- Keep the Codex `/goal`, Claude Code, and OpenClaw compatibility notes accurate as agent runtimes evolve.
- Cut releases when behavior changes.

## Why It Matters For Codex

Codex can do more than respond to one prompt. In long-running work, the quality of the goal determines whether the agent searches toward a verifiable outcome or loops around an ambiguous state.

This project directly supports Codex maintainers by making goals:

- measurable with proof commands, thresholds, artifacts, or rubrics;
- bounded by token/time budgets;
- safe around human-gated actions such as push, deploy, release, publish, delete, send, or purchase;
- reviewable before mutation through plan-first execution;
- portable across Codex, Claude Code, OpenClaw, Cursor, and custom agent harnesses.

## How Codex Credits Would Be Used

API credits would be used for open-source maintenance work, including:

- drafting and reviewing goal-contract examples for real software-maintenance tasks;
- turning user-reported failure modes into checklist updates and regression examples;
- running Codex-assisted reviews on incoming PRs for self-containedness, human-gate safety, and proof quality;
- generating and testing runtime-specific templates for Codex `/goal`, Claude Code subagents, OpenClaw tasks, and custom harnesses;
- maintaining release notes and compatibility docs as agent runtimes change.

## Current Evidence

- Public repository: <https://github.com/UncleJ-h/goal-setting-craft>
- License: MIT
- Core artifact: `SKILL.md`
- Validation artifact: `scripts/validate-goal.md`
- Examples: `examples/`
- Maintainer workflow examples: Codex PR review and release preparation
- References: `references/`
- Contribution guide: `CONTRIBUTING.md`
- CI: `.github/workflows/ci.yml`

## Roadmap

Near-term maintenance priorities:

1. Add an executable heuristic validator that catches obvious goal-contract omissions.
2. Expand real-world examples for data migrations and frontend QA.
3. Add runtime-specific templates for Codex `/goal`, OpenClaw, and Cursor.
4. Track failure modes reported by users and convert accepted cases into regression examples.
