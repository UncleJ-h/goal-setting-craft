---
name: goal-setting-craft
description: Use when user wants to define a goal for an AI agent (Codex /goal, Claude Code long task, autonomous agent OKR). Combines Locke-Latham goal-setting theory, OKR best practices, and Codex /goal mechanics. Especially critical when human-gate steps (push/deploy/delete) are involved — enforces hard-pause discipline to prevent token-burning loops.
license: MIT
---

# goal-setting-craft

> Goal design discipline for AI agents. Built from Locke-Latham goal-setting theory, Google OKR practice, Codex `/goal` runtime mechanics, and a real 8.4M-token failure case. The deliverable of this skill is one well-formed goal, not a longer prompt.

## When To Activate

Activate when the user is about to:

- Run `/goal` in Codex CLI for any task expected to last more than a single prompt-response cycle.
- Hand a Claude Code agent a long-horizon task (build a feature, refactor a module, ship a website, run an eval campaign).
- Define an OKR for an autonomous agent or a multi-agent team.
- Convert a vague human ask ("make it look premium", "fix the auth", "ship it") into a contract an agent can execute against a verifiable scoreboard.

Trigger phrases include "goal", "OKR", "objective", "long task", "/goal", "autonomous", "set up a goal", "long-running agent", "what should the agent's target be".

## Relationship To `setting-okrs-goals`

There is a separate skill called `setting-okrs-goals` focused on human and team OKRs (quarterly company objectives, strategy-to-execution bridge, organizational cascading). That skill is the right tool when the goal subject is a human team. **This skill is the right tool when the goal subject is an AI agent**, where additional concerns dominate: token budget, value-function design, human-gate semantics, and anti-loop discipline. Both skills are compatible; this one extends OKR thinking with the constraints unique to autonomous execution.

## Core Stance

A goal is not a prompt. A goal is a **durable task contract** attached to a thread or run, evaluated against an **externalized value function**. The dominant lever in goal quality is not the eloquence of the objective sentence; it is the design of the scoreboard, the guardrails, and the human-gate semantics.

This skill helps the user produce goals that:

1. Stay inside one objective.
2. Convert key results into proofs an agent can observe by itself.
3. Carry counter-metrics and non-goals so the agent cannot game the visible target.
4. Treat human authorization steps as **hard pauses**, not as continuable PENDING states.
5. Carry an explicit budget plus escalation rules, so the loop has stop conditions other than "completion".
6. Separate plan from execution, so search and commitment are distinct phases.

## The Six Iron Rules

These six rules are non-negotiable when authoring a goal with this skill. Every output must demonstrably encode all six.

### Iron Rule 1: One Objective Only

A goal carries one objective per thread, not a backlog. Goal-setting theory (Locke and Latham, 2002) shows that specific, difficult, single-direction goals beat vague or multi-objective goals on direction, persistence, and effort. Codex's own `/goal` guide says explicitly that a goal is "bigger than one prompt but smaller than an open-ended backlog" and warns against using a goal for a loose list of unrelated work.

When a user presents two or three objectives, this skill forces a choice:

- Pick the primary objective for this run.
- Demote the others to non-goals or queue them as future runs.
- If the user resists picking, the skill issues a `[CLARIFY]` block — it does not silently merge them.

### Iron Rule 2: KR = Proof, Not Aspiration

Every key result must be something the agent itself can observe. Acceptable KR forms:

- A command that exits zero (`pnpm test`, `cargo build --release`, `pytest tests/auth -q`).
- A deterministic threshold over a measurable metric (`p95 latency < 200ms on /api/login`, `bundle size < 250 KB`, `coverage >= 80%`).
- An artifact check (`docs/RELEASE_NOTES.md exists and contains version 0.4.0`).
- A judge-style eval with an explicit scoring rubric and threshold (LLM-as-judge with score >= 4/5 on a defined dimension), used as a complement, not as the sole signal.

Aspirational language ("looks premium", "feels production-grade", "is impressive") is rejected and pushed back to the user with a translation question: what command, file, metric, or rubric would make this objectively true?

### Iron Rule 3: Counter-Metrics And Non-Goals

A goal without counter-metrics invites the agent to game whatever proxy is easiest to move. The "Goals Gone Wild" literature (Ordonez, Schweitzer, Galinsky, Bazerman, 2009) documents this for human teams; in agent settings the pressure is stronger because there is no social moderation. Every goal authored by this skill must carry:

- At least one counter-metric (a quantity that must not get worse: test count, performance floor, accessibility score, error rate, public API surface).
- At least one non-goal stated as a refusal rule ("do not change the database schema", "do not delete tests", "do not introduce new top-level dependencies", "do not touch `infra/` or `migrations/`").
- A rollback path statement ("changes must be revertable via a single git revert; do not rewrite history; do not force-push").

### Iron Rule 4: Human Gate = Hard Pause

This rule comes from a real incident on 2026-05-09 in which a Codex `/goal` run burned 8,456,391 tokens because "waiting for push authorization" was treated as a continuable state. The agent kept entering wake / heartbeat / re-report cycles, accumulating no progress and consuming budget.

Every goal authored by this skill must include a Human Gate clause covering, at minimum, these verbs: `push`, `deploy`, `release`, `publish`, `delete`, `drop`, `rm -rf`, `migrate down`, `send`, `purchase`, `pay`, `email`, `dm`, `announce`. The clause encodes:

1. On reaching such a step, emit exactly one `BLOCKED` status line stating which authorization is missing and why it cannot be self-authorized.
2. After emitting the `BLOCKED` line, do not wake, do not heartbeat, do not re-report `PENDING`, do not poll for state changes.
3. Resume only on an explicit human authorization message that names the action.
4. If no authorization arrives within the budget, summarize progress and remaining blockers, then terminate the run cleanly.

A `PENDING` loop is not waiting. It is burning. The Human Gate clause is what turns waiting into actual silence.

### Iron Rule 5: Budget And Escalation Rules

Every goal authored by this skill must specify:

- A token budget (or run-time budget) beyond which the agent stops new substantive work.
- A failure budget (after N consecutive failed attempts on the same sub-step, escalate or pause; do not retry indefinitely).
- A scope-creep rule: if the agent discovers that achieving the objective requires changing something outside the declared scope, it pauses and asks instead of expanding silently.
- An ambiguity rule: if two success criteria conflict, it pauses and asks instead of picking one and burying the conflict.

Escalation outputs always include the same triple: what was attempted, what is blocked, what the next best handoff would be.

### Iron Rule 6: Plan-First, Execute-Second

Exploration and exploitation are different phases. A goal that compresses them into one continuous loop will either over-explore (rediscovering context every wake) or over-exploit (committing to the first plausible path). This skill enforces a two-phase structure:

- Phase A (plan): the agent maps the relevant code or data, runs baseline checks, locates the actual bottleneck, and proposes a short plan with the smallest useful change set. This phase ends with an artifact (`PLAN.md`, a checklist, or an inline plan block) that is reviewable before any mutation.
- Phase B (execute): the agent makes one focused change at a time, reruns the relevant proof commands after each meaningful change, and updates a short progress log. No batch edits across unrelated areas.

For non-trivial goals, the user should be encouraged to draft the plan first, validate it, then promote it into `/goal`. The plan is the cheapest place to find a wrong objective.

## Policy And Value, Functionally

Underneath the six iron rules there is one technical claim worth naming. A well-authored goal wires two functional networks at once:

- **Policy** — what the agent should do next. Wired by available tools, edit scope, phase discipline (Plan/Execute), subagent routing, and refusal rules.
- **Value** — whether the current trajectory is heading toward the goal. Wired by Tier 1 deterministic checks, counter-metrics, the schedule of checks, and termination conditions.

This is not a metaphor borrowed from AlphaGo for color. It is the same control structure: an agent without a value function searches blindly, and an agent without a policy expands too many branches. Iron Rule 2 (KR = Proof) is the value wiring. Iron Rules 3 and 6 (Counter-Metrics, Plan-First) shape both. Iron Rule 4 (Human Gate) is the termination condition for the most expensive failure mode this skill has actually seen in production.

For the full treatment — academic anchors (AlphaGo, ReAct, SWE-agent, LATS, Options framework), wiring checklists, and the policy/value reconstruction of the 8.4M-token incident — see `references/policy-and-value-networks.md`.

## The Authoring Workflow

When a user invokes this skill to author a goal, run the following five-step workflow.

### Step 1: Intent Extraction

Read what the user wrote. Translate it into a single declarative objective sentence using one verb of change ("ship", "refactor", "migrate", "instrument", "fix", "publish", "harden"). If the user used vibe words ("premium", "world-class", "牛逼", "high-end"), explicitly flag them as undefined and ask: what is the operational meaning of this word in this codebase or product?

If the user gives multiple objectives, force a primary pick (Iron Rule 1).

### Step 2: Proof Translation

For each piece of "what good looks like" the user gives, translate it into one of:

- A command + expected exit code.
- A metric + threshold + measurement source.
- An artifact + content check.
- A judge-style eval + rubric + threshold (only as a complement).

If a vibe word resists translation, ask once with concrete examples ("would success here mean Lighthouse Performance >= 90 on the homepage at mobile preset?", "would success here mean a screenshot diff approved by you?"). If after one round it still resists, mark the criterion as `JUDGE-PENDING` and require a manual checkpoint, rather than letting it propagate as an aspirational KR.

### Step 3: Guardrail Population

Populate non-goals, counter-metrics, and rollback path. Default counter-metrics by domain:

- Frontend / website: bundle size floor, Lighthouse Performance/Accessibility floor, no regressions on existing E2E tests.
- Backend / service: existing test count must not decrease, p95 latency floor, error budget floor, public API surface unchanged unless declared.
- Data / migration: row counts on critical tables must reconcile, schema changes must be reversible or explicitly approved, no destructive operations without authorization.
- Content / writing: voice and structural conventions defined elsewhere must not regress; deliverable length and format declared up front.

Always include a rollback path statement.

### Step 4: Human Gate And Budget

Write the Human Gate clause from the standard template (Iron Rule 4). Set a token or time budget defensible by reference to similar past runs; if no reference exists, set a conservative budget and an explicit escalation point at 50% consumption.

### Step 5: Render The Goal

Use the template in `references/templates/goal-template-en.md` (or `goal-template-cn.md` for Chinese). The output is one self-contained block the user can paste into `/goal`, an agent's task field, or a PLAN.md. Do not embellish; the goal block is a contract, not a pitch.

After rendering, run the validation checklist in `scripts/validate-goal.md` and report any failed checks.

## Smoke Test: The "High-End Website" Case

This is the real failure case from 2026-05-09. The original goal was authored as roughly:

> "I want a high-end website that looks impressive."

Plus an offhand instruction to "fix the failing staging deploy".

What the agent did with that goal:

- Could not anchor "high-end" to any observable signal, so it kept exploring instead of committing.
- Hit a push step requiring user authorization, but had no Human Gate clause.
- Treated "waiting for push authorization" as a continuable state and entered a wake / heartbeat / re-report cycle.
- Burned **8,456,391 tokens** before terminating.

What this skill produces from the same intent. The corrected goal block:

```text
/goal
Objective: Ship a redesigned marketing site for example.com that meets a defined production quality bar and deploys successfully to your staging platform, in a single feature branch ready for human review.

Context to read first:
- repo: <your-repo>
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
6. A staging deploy to your staging platform completes successfully and the deploy URL is recorded in PR description.
7. PR description includes: changed files, commands run, before/after Lighthouse numbers, before/after bundle size, screenshots at three viewports.

Counter-metrics and non-goals:
- Existing E2E test count must not decrease.
- No new top-level npm dependencies without explicit approval (devDependencies allowed only for build/test tooling).
- No changes to `api/`, `infra/`, or database schema.
- No changes to public API routes consumed by other clients.
- Do not touch analytics or tracking IDs.
- Rollback: every change must be revertable via single git revert on the merge commit. No history rewrites, no force pushes.

Human Gate (hard pause):
For any of these actions — `git push`, deploy to production, delete files, drop tables, send emails, publish announcements, purchase services, change DNS, rotate secrets — emit exactly one BLOCKED line stating the missing authorization, then stop. Do not wake, do not heartbeat, do not re-report PENDING. Resume only on an explicit human reply naming the action ("OK push to origin/feature/site-redesign"). If no authorization arrives within budget, summarize and terminate.

Working style:
- Phase A (plan): produce PLAN.md before any code edit. PLAN.md must list the smallest change set that could plausibly meet Done conditions, with file-level scope.
- Phase B (execute): one focused change at a time. After each change, rerun the relevant proof from Done. Update progress.log with checkpoint, evidence, next step.
- No batch edits across unrelated areas. No speculative refactors.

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

This is the same intent. It is approximately ten times longer than the original. It would have prevented the 8.4M-token incident at the Human Gate clause alone.

## Anti-Patterns This Skill Refuses

- Vibe goals. "Make it look premium" without translation is rejected.
- Multi-objective threads. "Refactor auth and also redo the dashboard" is split.
- Aspirational KRs. "Tests should pass" without naming the test command is rejected. "Performance should be good" without a metric and threshold is rejected.
- Missing Human Gate. Any goal involving deploy, push, delete, send, publish, purchase, or migrate without a Human Gate clause is rejected.
- Missing budget. Any long-running goal without a token or time budget is rejected.
- Goals that double as plans. If the user wrote step-by-step procedure as the goal, redirect them to draft a PLAN.md first and promote a refined objective afterwards.

## HR Perspective: Agent Goals As Externalized OKRs

This skill draws explicitly on HR and OKR practice because the structural problem is the same: **align effort toward the real outcome rather than the easiest-looking proxy**. Three transfers worth naming:

1. With humans, OKRs align motivation and review. With agents, goals align search and verification. The cadence shifts from quarterly to per-run, but the discipline of writing measurable evidence remains.
2. Stretch targets work for humans because social context moderates how the target is interpreted. Agents have no such moderation. Stretch language without a defensive counter-metric tends to produce metric-gaming or overfitting to the proxy.
3. The hardest part of OKRs is not setting targets — it is defining success well enough that people focus and do not game the system. The hardest part of agent goals is the same, intensified by token cost and lack of judgment about reversibility.

The HR habit that transfers most directly is the practice of asking "what observable evidence would make me believe this objective was met?" Every KR in this skill is the answer to that question.

## References

- `references/theory-okr-and-goal-setting.md` — Locke-Latham theory and Google re:Work OKR practice with citations.
- `references/codex-goal-mechanics.md` — `/goal` runtime: persistence, budgets, compaction, pause/resume.
- `references/reward-engineering.md` — KR design as value function design; deterministic checks vs. judge-style evals.
- `references/policy-and-value-networks.md` — how policy ("what to do next") and value ("am I getting warmer") wire into a goal block, with AlphaGo / ReAct / SWE-agent / LATS / Options-framework anchors.
- `references/failure-modes.md` — catalogue of failure modes including the 8,456,391-token Human Gate incident.
- `references/portability-openclaw.md` — applicability assessment for OpenClaw (judgment: PARTIAL; see file for detail).
- `references/templates/goal-template-en.md` — English goal template.
- `references/templates/goal-template-cn.md` — Chinese goal template (中文).
- `scripts/validate-goal.md` — pre-flight checklist a human or agent runs against a drafted goal before invoking it.

## One-Line Summary

A goal is a contract whose teeth are in its scoreboard, its guardrails, and its human gates. Write those right and the agent stays useful; write them lazily and the agent burns tokens with a smile.
