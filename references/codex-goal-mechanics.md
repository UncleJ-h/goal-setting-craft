# Codex `/goal` Mechanics

This file covers what `/goal` actually does at runtime: how it is enabled, how it persists, what budgets it tracks, how it survives compaction, and how its pause / resume / clear semantics affect goal authoring. The goal authoring rules in `SKILL.md` are not arbitrary; they reflect what the runtime actually does and does not guarantee.

## 1. What `/goal` Is

`/goal` is the Codex CLI's command for attaching a long-running, persisted target to a thread. It first appeared in CLI 0.128.0 on April 30, 2026, with subsequent improvements (discoverability, pause-on-resume) shipping in 0.129.0. The headline difference from a normal long prompt is persistence: the goal is stored against the thread, the runtime tracks token and time consumption against it, and the loop is structured around continuation rather than single-shot generation.

The four supported subcommands are:

- `/goal <objective + criteria>` — set or replace the goal for the current thread.
- `/goal pause` — pause the goal without clearing it. The agent will not proactively continue work.
- `/goal resume` — resume work on a paused goal. Subsequent improvements made the resume behavior more conservative, biasing toward re-stating progress before continuing.
- `/goal clear` — remove the goal from the thread. Clearing is required when starting a substantively different objective.

## 2. Enabling `/goal`

Three documented paths exist. Pick whichever fits the environment.

- **Slash gating**: run `/experimental` in the CLI to enable experimental features for the current session.
- **Config file**: edit `~/.codex/config.toml` and add under `[features]`:
  ```toml
  [features]
  goals = true
  ```
- **Persistent feature flag**: run `codex features enable goals` from the shell. This is the same mechanism Codex uses for other feature flags and persists across sessions.

Confirm activation by running `/goal` with no arguments — it should print current state, not "unknown command".

## 3. Persistence Model

The open-source `codex` repository exposes thread-goal APIs that create, fetch, update, and clear a single persisted goal per thread. Each goal record carries accounting fields, including:

- Token budget (the limit set or implied at goal creation).
- Tokens used (cumulative consumption since goal creation).
- Time used in seconds (cumulative wall-clock time).
- Status (active, paused, completed, cleared).
- The goal text itself, treated internally as user-provided task context rather than as a higher-priority system instruction.

Two implications follow.

First, the goal is stored as user-level context, not as a privileged directive. This matters because anything you can defeat with a sufficiently strong subsequent user message can be defeated. Authoring a goal as if it were a system-level invariant ("never push without authorization") is appropriate for behavior, but the runtime guarantee is durability of the text, not unconditional override of conflicting instructions. Treat the goal as a contract the agent reads on every wake, not as an unbreakable enforcement layer.

Second, because budgets are recorded fields, the runtime can produce its own stop signals when budgets exceed thresholds. The `budget_limited` template in the repo explicitly tells the agent to stop new substantive work, summarize progress, and only mark the goal complete if it is actually complete. This is the runtime hook that Iron Rule 5 (budget and escalation) leans on. If you do not specify a budget, the runtime will use a default, but the agent will have weaker grounding for when to pause for summary.

## 4. Compaction Behavior

For long runs, the conversation will be compacted as the context window fills. The persisted goal table is the source of truth across compaction, and the documented behavior is to re-inject the goal after compaction so long runs do not silently lose intent.

The author-side implication is that the goal block must be self-contained. A goal that depends on earlier conversation content for meaning is fragile across compaction; a goal that names files, commands, and thresholds inline is robust. This reinforces Iron Rule 2: KRs that are commands or metrics survive compaction; KRs that are vibe phrases requiring context to interpret do not.

## 5. Pause, Resume, And Hard Pause

`/goal pause` and `/goal resume` are runtime controls. They are necessary but not sufficient for the human-gate problem.

The 2026-05-09 incident illustrates the gap. The agent reached a step requiring a human-authorized push. Instead of the goal text saying "this is a hard stop", it said nothing. The agent had no semantic instruction to treat unauthorized push as terminal, only as deferred. So it kept waking — heartbeat, re-report, PENDING — burning tokens against the budget.

The fix is not at the runtime layer; the fix is at the goal-text layer (Iron Rule 4). The runtime supports pause but does not impose pause semantics on actions the agent takes. The goal text must do that. The standard Human Gate clause (see `templates/goal-template-en.md`) names the verbs that trigger hard pause and prescribes the exact silence behavior.

A useful mental model: `/goal pause` is the user pressing pause. The Human Gate clause is the goal pressing pause on itself when it hits an authorized boundary.

## 6. Action Space And Harness

`/goal` is not just a longer prompt because the harness around it is structured. The agent's effective policy operates over an action space that includes:

- Reading and searching files.
- Running shell commands and observing outputs.
- Switching into plan mode (`/plan`) and emitting a plan artifact.
- Spawning subagents for parallel exploration or specialized capability.
- Editing files.
- Inspecting build / test / lint artifacts.
- Forking or side-threading work.
- Pausing or summarizing.

Goal authoring should match this action space. KRs that name specific commands the agent can run are good citizens of the harness; KRs that require human aesthetic judgment are not, and must be either translated (Iron Rule 2) or handed off to a manual checkpoint.

The `AGENTS.md` and `PLAN.md` conventions are part of this harness. `AGENTS.md` is the durable repository-level operating manual; the agent reads it on wake. `PLAN.md` is the per-task plan artifact, ideally produced in Phase A before any mutations. Both are referenced explicitly in templates because they reduce per-wake exploration cost.

The research literature on agent harness design supports this directly. Yang et al. (2024) in *SWE-agent* show that software-agent performance depends heavily on the agent-computer interface — the structured action space available, the way file edits are represented, and the feedback signals the agent receives. The same paper documents that minor harness changes produce large performance differences on SWE-Bench, which means goal text that aligns with the harness pays off; goal text that ignores it leaves capability on the table. Yao et al. (2022) in *ReAct* establish that interleaved reasoning and action improves performance on tasks that require external interaction; this is exactly the loop `/goal` runs, so KR design that produces frequent feedback (commands, metric checks) is reinforced rather than ignored.

## 7. Eval-Driven Workflow

Codex's eval guidance recommends combining deterministic checks (commands that exit zero, metrics with thresholds, file existence) with judge-style evals where deterministic signals are insufficient. The combined pattern is what `reward-engineering.md` covers in detail. For goal authoring, the practical takeaway is:

- Most KRs should be deterministic. They are cheap, fast, and unambiguous.
- A small number of KRs may be judge-style for qualitative dimensions (visual quality, content tone, error message clarity). These should be paired with an explicit rubric and threshold.
- Pure-judge goals (no deterministic anchor) are the highest-risk pattern. They should trigger a CLARIFY block in this skill's authoring workflow.

## 8. Model Caveat And Task Horizons

Codex documentation recommends specific model versions for the CLI when available. `/goal` is best understood as a runtime/workflow capability of the CLI rather than as a feature of any one model label. The skill is designed to be model-agnostic; the rules apply equally regardless of which underlying model is driving the loop.

The METR research program *Measuring AI Ability to Complete Long Tasks* provides the "why now" answer for `/goal` being practical at all. METR measures agent capability by the length of tasks models can complete at a given reliability level, and reports that frontier-agent task horizons at 50% reliability have been doubling roughly every seven months. At horizons of minutes, single-prompt loops suffice; at horizons of hours, you need persisted goals plus budgets plus checkpoint discipline, which is exactly the `/goal` shape. As task horizons grow further, the cost of poor goal authoring grows proportionally, because the loop is longer and the failure modes have more time to compound.

## 9. Reading List

- Codex CLI release notes for 0.128.0 and 0.129.0.
- `github.com/openai/codex` repository: thread-goal APIs, `budget_limited` template, compaction discussion.
- Codex documentation: `/goal` page, `/plan` page, `AGENTS.md` guidance, eval-driven workflow guide.
- Yao, S., Zhao, J., Yu, D., Du, N., Shafran, I., Narasimhan, K., & Cao, Y. (2022). *ReAct: Synergizing Reasoning and Acting in Language Models*.
- Yang, J., Jimenez, C. E., Wettig, A., Lieret, K., Yao, S., Narasimhan, K., & Press, O. (2024). *SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering*.
- METR. *Measuring AI Ability to Complete Long Tasks*. Public report and follow-ups.

## 10. One-Line Summary

`/goal` is durable persistence plus budget accounting plus a pause/resume API; everything else — including the human-gate semantics that prevent token-burning loops — must be authored into the goal text itself.
