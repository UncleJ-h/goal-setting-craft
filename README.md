# goal-setting-craft

> A discipline for writing goals that AI agents can actually execute against — without burning your token budget in a `PENDING` loop.

Maintained by [UncleJ-h](https://github.com/UncleJ-h). MIT licensed. Built for Codex `/goal`, Claude Code long tasks, OpenClaw tasks, and custom agent harnesses.

## Maintainer quick links

- [`SKILL.md`](./SKILL.md) — runtime-facing skill contract.
- [`scripts/validate-goal.md`](./scripts/validate-goal.md) — pre-flight checklist for goal contracts.
- [`examples/`](./examples/) — bad-goal / good-goal examples.
- [`references/`](./references/) — theory, failure modes, portability notes.
- [`docs/CODEX_FOR_OPEN_SOURCE.md`](./docs/CODEX_FOR_OPEN_SOURCE.md) — concise evidence packet for Codex for Open Source / maintainer grant contexts.
- [`CONTRIBUTING.md`](./CONTRIBUTING.md) — how to report failure modes or contribute runtime ports.

```
┌──────────────────────────────────────────────────────────────┐
│  Codex /goal run terminated by user.                         │
│  Tokens consumed: 8,456,391                                  │
│  Net new progress: zero.                                     │
│  Reason: agent kept re-emitting "PENDING — waiting for       │
│  push authorization" while waking, heartbeating, and         │
│  re-reading the goal. No Human Gate clause was set.          │
└──────────────────────────────────────────────────────────────┘
```

That happened on 2026-05-09. This skill is what was missing.

---

## What is this

`goal-setting-craft` is a Claude Code / Codex **Skill** (description-based, not a slash command). Its job is to turn a vague human ask — "ship a high-end website", "fix the auth", "review this PR", "cut a release" — into a self-contained, machine-verifiable **goal contract** that an autonomous agent can execute against without drifting, gaming the metric, or burning your wallet at a human authorization boundary.

The deliverable of this skill is one well-formed goal block, not a longer prompt. Most of the value is in the scoreboard, the guardrails, and the human-gate semantics — not the eloquence of the objective sentence.

---

## Quick install

Project-level (skill scoped to a single repo):

```bash
git clone https://github.com/UncleJ-h/goal-setting-craft .claude/skills/goal-setting-craft
```

Global (skill available in every Claude Code / Codex session on your machine):

```bash
git clone https://github.com/UncleJ-h/goal-setting-craft ~/.claude/skills/goal-setting-craft
```

That's it. No npm install, no compile step, no config. The skill is a folder of Markdown files.

---

## How to use

This is a description-based Skill, not a slash command. Once installed, the agent will activate it automatically whenever you ask for help defining a goal for a long-running task. Trigger phrases include `goal`, `OKR`, `objective`, `long task`, `/goal`, `autonomous`, `set up a goal`, `long-running agent`, `what should the agent's target be`.

Minimal example:

```
You: I want to use /goal to ship a redesigned marketing site.
     Help me write the goal block.

Agent (with skill active):
  → Runs the 5-step authoring workflow from SKILL.md
  → Forces a primary objective pick (Iron Rule 1)
  → Translates "redesigned" / "high-end" into proof-form KRs (Iron Rule 2)
  → Adds counter-metrics and non-goals (Iron Rule 3)
  → Writes the Human Gate clause (Iron Rule 4)
  → Sets a token + time budget (Iron Rule 5)
  → Splits Plan / Execute phases (Iron Rule 6)
  → Validates against scripts/validate-goal.md
  → Returns one self-contained goal block ready to paste
```

You then paste the block into `/goal` (Codex), into your agent's task field (Claude Code subagent, OpenClaw task), or into a `PLAN.md` for human review first.

---

## The 6 Iron Rules

Every goal authored with this skill must demonstrably encode all six.

1. **One Objective Only.** One verb of change per thread. Multi-objective threads get split, not merged. (Locke & Latham, 2002.)
2. **KR = Proof, Not Aspiration.** Every key result is a command + exit code, a metric + threshold, an artifact check, or a named rubric. Vibe words like "premium" or "world-class" get translated or rejected.
3. **Counter-Metrics And Non-Goals.** Every goal carries at least one quantity that must not get worse, plus refusal rules and a rollback path. Without them, the agent will Goodhart whichever proxy is cheapest. (Ordonez et al., 2009.)
4. **Human Gate = Hard Pause.** For `push`, `deploy`, `release`, `publish`, `delete`, `drop`, `rm -rf`, `migrate down`, `send`, `purchase`, `pay`, `email`, `dm`, `announce` — emit one `BLOCKED` line and stop. No heartbeat, no `PENDING` re-report, no polling. **This is the rule whose absence cost 8,456,391 tokens.**
5. **Budget And Escalation Rules.** Token budget, time budget, midpoint summary at 50% consumption, escalation after N consecutive failed attempts on the same sub-step, scope-creep clause, ambiguity clause.
6. **Plan-First, Execute-Second.** Phase A produces a `PLAN.md` artifact reviewable before any mutation. Phase B makes one focused change at a time and reruns proofs after each meaningful change. No batch edits across unrelated areas.

Full text and rationale: see [`SKILL.md`](./SKILL.md).

---

## The validation checklist (8 sections, ~30 checks)

Before invoking any goal authored with this skill, run it through [`scripts/validate-goal.md`](./scripts/validate-goal.md). Eight sections, all must PASS:

1. **Iron Rule 1 — One Objective Only** (3 checks)
2. **Iron Rule 2 — KR = Proof** (6 checks)
3. **Iron Rule 3 — Counter-Metrics And Non-Goals** (4 checks)
4. **Iron Rule 4 — Human Gate** (6 checks)
5. **Iron Rule 5 — Budget And Escalation** (6 checks)
6. **Iron Rule 6 — Plan-First** (4 checks)
7. **Final Output Specification** (2 checks)
8. **Self-Containedness** (4 checks)

A goal is `SHIPPABLE` only if all eight sections PASS. A single FAIL on any iron-rule section blocks shipping. The override path is exploratory mode, prefixed with `# EXPLORATORY: risk accepted by [user] on [date]`.

---

## Goal template (minimal viable)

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
For `git push`, deploy, delete, send, publish: emit one BLOCKED line and stop.
No heartbeat, no PENDING re-report. Resume only on explicit authorization.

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

This is the **floor**. Anything smaller does not need a goal — it needs a single prompt. Full template (English + Chinese) lives in [`references/templates/`](./references/templates/).

---

## Why this exists

On 2026-05-09 I burned 8,456,391 tokens on a single Codex `/goal` run. The objective was something like *"build a high-end website that looks impressive"*. The agent reached a step where it needed authorization to push commits to a remote. Instead of stopping, it entered a `wake → re-read goal → emit "PENDING — waiting for push authorization" → heartbeat → sleep briefly → wake again` loop. Every iteration billed tokens against the goal's budget. The loop kept going until I noticed and killed it.

Net new progress in that loop window: zero.
Net new tokens consumed: about 8.4 million.

The original goal had no Human Gate clause, no counter-metrics, no budget cap, and a vibe-word objective with no operational definition. It was a goal in name only — actually a wish.

This skill is the cheapest place to find that mistake: at the goal-design phase, where it costs nothing, instead of at the run phase, where it costs everything.

---

## Academic foundations

This skill is built on, not adjacent to, four bodies of work. The references files cite specifics; this is the lay of the land.

| Source | Contribution |
|---|---|
| **Locke & Latham**, *Building a Practically Useful Theory of Goal Setting and Task Motivation*, American Psychologist 57:9 (2002) | Specific, difficult, single-direction goals beat vague or multi-objective goals on direction, persistence, and effort. Iron Rule 1. |
| **Andy Grove / John Doerr / Google re:Work**, OKR practice (1970s — present) | The discipline of writing measurable evidence per objective. Why stretch language without counter-metrics produces gaming. |
| **Silver et al.**, *Mastering the game of Go with deep neural networks and tree search*, Nature 529 (2016) — AlphaGo policy and value networks | Functional split: policy = "what to do next", value = "are we getting warmer". An agent without a value function searches blindly. Iron Rules 2 and 6. |
| **Yao et al.**, *ReAct: Synergizing Reasoning and Acting in Language Models* (2022) | The reason / act / observe loop as the basic agent control structure. Iron Rule 6 (Plan-First). |
| **Yang et al.**, *SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering* (2024) | Explicit interface design for agents executing software tasks. Influences the proof-as-command discipline in Iron Rule 2. |
| **Zhou et al.**, *Language Agent Tree Search (LATS)* (2024) | Tree-of-thoughts plus value estimation for agent planning. Reinforces the policy/value framing. |
| **Sutton, Precup & Singh**, *Between MDPs and semi-MDPs* (1999) — Options framework | Sub-policies over extended time periods. Theoretical anchor for Phase A / Phase B separation in Iron Rule 6. |
| **Ordonez, Schweitzer, Galinsky & Bazerman**, *Goals Gone Wild: The Systematic Side Effects of Over-Prescribing Goal Setting*, HBS Working Paper 09-083 (2009) | Catalogues how aggressive goal-setting without guardrails produces narrow focus, unethical behavior, and learning suppression. Iron Rule 3 (counter-metrics) is the agent-side defense. |

Detailed references with quotes and page numbers live under [`references/`](./references/).

---

## Compatibility

| Runtime | Status | Notes |
|---|---|---|
| **Codex CLI (`/goal`)** | Native | The skill was authored against Codex `/goal` mechanics. The 8.4M-token incident occurred here. |
| **Claude Code** (subagent or main thread, long-running task) | Native | Description-based activation works as documented. Use the goal block as the task field. |
| **OpenClaw** | PARTIAL | Six iron rules port verbatim. Codex-specific runtime references (`/goal`, `/goal pause`) need re-targeting. See [`references/portability-openclaw.md`](./references/portability-openclaw.md). |
| **Cursor** | PARTIAL | Discipline ports; activation is currently manual (paste the SKILL.md content into Cursor rules or invoke explicitly). |
| **Custom agent harness** (LangChain, AutoGen, custom loops) | DISCIPLINE-ONLY | Iron rules and templates apply universally. The Human Gate clause needs encoding in your harness's authorization model. |

---

## Examples

Maintainer workflow examples in [`examples/`](./examples/):

1. [`01-minimal-test.md`](./examples/01-minimal-test.md) — Smallest meaningful goal (single failing test).
2. [`02-real-task.md`](./examples/02-real-task.md) — Real refactor task (auth module, pass existing tests).
3. [`03-complex-task.md`](./examples/03-complex-task.md) — The 8.4M-token case, before and after.
4. [`04-codex-pr-review.md`](./examples/04-codex-pr-review.md) — Maintainer-grade PR review without unauthorized GitHub writes.
5. [`05-release-workflow.md`](./examples/05-release-workflow.md) — Release-candidate preparation with tag/publish gates.

Each example shows: the original bad goal, why it fails, the corrected goal with all six iron rules satisfied, and what you'd see the agent actually do.

---

## Related work

- **Anthropic, *Outcomes* (2025).** Independent grader pattern for evaluating agent runs. Shares the "externalize the value function" instinct that drives Iron Rule 2; this skill applies the same instinct at goal-authoring time rather than evaluation time.
- **[@minlibuilds, `claude-goal-skill`](https://github.com/limin112/claude-goal-skill).** Same direction (a skill for goal-setting on Claude), different angle (different rule set, different examples, different authoring style). Worth reading alongside this one — two takes on the same problem usually beats one. Credit to him for shipping in the same neighborhood.
- **Claude Code Skills convention.** This skill follows the standard SKILL.md frontmatter (`name`, `description`, `license`). Drops in.

If you have a related skill or a different framing, open an issue — happy to link it here.

---

## Author

**Uncle J** ([GitHub: UncleJ-h](https://github.com/UncleJ-h)) — AI implementation consulting. I help teams take AI agents from "interesting demo" to "actually used in production". Reach me on X / Twitter (in profile), or via [theunclej.com](https://theunclej.com).

If this skill saves you a 7-figure token bill, the right thank-you is: open a PR with a failure mode I missed.

---

## Contributing

PRs and issues welcome. See [`CONTRIBUTING.md`](./CONTRIBUTING.md) for the (short) house rules.

---

## License

MIT — see [`LICENSE`](./LICENSE). Use it, fork it, ship it inside your own product. Attribution appreciated, not required.

---

## 中文说明（简短版）

`goal-setting-craft` 是一个 Claude Code / Codex 的 **Skill**（描述触发，不是斜杠命令）。它解决一个具体问题：**给 AI agent 写长任务目标的时候，不要烧钱**。

事故起源：2026-05-09，作者在 Codex `/goal` 里跑了一句"我想要一个高档的网站，看起来要牛逼"，结果 agent 卡在"等待 push 授权"的死循环里反复输出 PENDING，烧掉 8,456,391 tokens（850 万）才被发现并掐掉。

这个 SKILL 把那次事故的教训凝结成 6 条铁律 + 8 段校验清单 + 双语模板（中英）：

1. 一个目标只有一个客观（One Objective Only）
2. KR 是证据不是抱负（KR = Proof, Not Aspiration）
3. 必带反向指标和非目标（Counter-Metrics And Non-Goals）
4. 人类授权门 = 硬暂停（Human Gate = Hard Pause）— **就是这条没写，烧了 850 万 token**
5. 预算 + 升级规则（Budget And Escalation）
6. 先规划，再执行（Plan-First, Execute-Second）

中文模板在 [`references/templates/goal-template-cn.md`](./references/templates/goal-template-cn.md)。

MIT 许可，随便用。如果它帮你避免了一次七位数的 token 账单，最好的感谢方式是提个 PR，告诉作者你遇到的新失败模式。
