# Policy And Value Networks: How They Wire Into A Goal

This file covers the deepest technical layer of goal authoring. The six iron rules in `SKILL.md` are the *what*; this file is the *why* in the language of agent architecture. Two ideas anchor everything below.

> **Policy** answers: *what should the agent do next?*
>
> **Value** answers: *am I getting warmer toward the goal?*

When you author a goal, you are not just writing a prompt. You are wiring both networks: telling the agent which actions are in its action space (policy) and how to score whether the current trajectory is on track (value). Most low-quality goals fail because the author wired the policy explicitly but left the value function as an aspirational adjective.

## 1. Where Policy And Value Come From: Academic Anchors

### 1.1 AlphaGo (Silver et al., 2016, Nature)

The cleanest published illustration of the two networks working together. AlphaGo combined:

- A **policy network** that proposed move probabilities given a board state (narrowed the search).
- A **value network** that estimated the probability of winning from a given board state (scored positions without rolling out to the end of the game).
- Monte Carlo Tree Search that used both: policy to guide which branches to expand, value to score leaf states.

The lesson for `/goal`: an agent without a value function searches blindly; an agent without a policy expands too many branches. Both are needed. A goal that supplies both lets the loop be productive.

### 1.2 ReAct (Yao et al., 2022)

ReAct showed that interleaving reasoning traces with actions outperforms either pure reasoning or pure action selection on tasks requiring environment interaction. In ReAct terms:

- The agent's **thought** is the policy proposing the next action.
- The agent's **observation** is the value-relevant feedback from the environment.
- Reasoning improves when thought and observation alternate.

The lesson for `/goal`: structure the goal so the agent must alternate proposal (policy) and observation (value), not produce a long monologue and then act once. The Phase A (plan) / Phase B (execute) split in Iron Rule 6 is a ReAct cadence at the goal level.

### 1.3 SWE-agent (Yang et al., 2024)

SWE-agent demonstrated that software-agent performance depends not on the underlying model alone but on the *interface* — the action space, the file viewer, the test runner, the search tool. Two agents on the same model with different harnesses achieved very different SWE-bench scores.

The lesson for `/goal`: the policy is not just "what the model decides"; it is also "what the harness lets the model do". A goal that does not name the relevant tools and entry points effectively shrinks the policy. A goal that names them (read AGENTS.md, run `pnpm test`, edit files under `src/`) effectively widens the policy in the right direction.

### 1.4 LATS — Language Agent Tree Search (Zhou et al., 2024)

LATS extended LLM-agent design with explicit tree search guided by a learned value function over trajectories. Branches are scored, expanded, or pruned based on the value estimate. This is the closest published cousin to what a well-authored `/goal` does at the loop level: explore a small number of plans, score them, commit to the highest-value one.

The lesson for `/goal`: even when the runtime does not literally implement tree search, you can simulate the discipline by forcing the agent to enumerate two or three candidate plans, score them against the KRs, and commit. This is what `/plan` and `PLANS.md` are for.

### 1.5 Options Framework (Sutton, Precup, Singh, 1999)

The classical RL paper introducing **options** — temporally extended actions that operate above the primitive-action level. An option has an initiation set, a policy, and a termination condition. Options enable planning over longer horizons by abstracting away the primitive details.

The lesson for `/goal`: a goal is an option in this exact sense. The objective is the option's reward; the Done conditions are the termination condition; the iron rules form the policy that runs while the option is active. Without termination conditions and counter-metrics, the option cannot terminate — it just runs until budget runs out. The 8.4M-token incident on 2026-05-09 is precisely an option that lacked a clean termination condition for the "waiting for human authorization" sub-state.

## 2. Wiring The Policy In A Goal Block

The agent's effective policy at any moment is shaped by four things. A goal author has direct control over the first three.

### 2.1 Available Tools (The Action Space)

The single biggest policy lever. Tell the agent explicitly:

- Which slash commands are in scope (`/plan`, `/goal`, `/test`, project-specific commands).
- Which CLI tools are available (`pnpm`, `cargo`, `pytest`, `git`, `lighthouse`).
- Which files or directories may be edited.
- Which subagents may be spawned (and which may not).
- Whether plan-mode is required before edit-mode.

Concrete: a goal that says "use `/plan` first, then make edits only under `src/auth/`" has a much narrower and more useful policy than a goal that says "fix the auth bug". The first goal also passes the SWE-agent test: the harness shape is part of the contract.

### 2.2 Phase Discipline (Action Mode)

Iron Rule 6 (Plan-First, Execute-Second) is a policy structure. Phase A allows reading, searching, and proposing; it forbids mutation. Phase B allows mutation but only one focused change at a time. This split prevents two failure modes:

- **Premature commitment**: the agent edits before exploring.
- **Eternal exploration**: the agent keeps reading and never commits.

Encode it in the goal block by writing:

```text
Working style:
- Phase A (plan): produce PLAN.md before any code edit. PLAN.md must list the smallest change set that could plausibly meet Done conditions, with file-level scope.
- Phase B (execute): one focused change at a time. After each change, rerun the relevant proof from Done.
```

The agent reads this on every wake. The policy is the same on wake 1 and wake 50.

### 2.3 Subagent Routing (Policy Specialization)

For complex goals, the policy is itself a tree: top-level agent dispatches to specialized subagents. The goal block can wire this explicitly:

```text
Subagent routing:
- For pure-CSS visual changes, dispatch to design-engineer subagent.
- For test authoring, dispatch to tdd-guide subagent.
- For deployment configuration, dispatch to platform-infrastructure subagent and pause for human review before applying.
```

This is a literal policy network at the team level. The top-level "policy" decides which specialist gets the action; the specialist's policy then decides the primitive action.

### 2.4 Refusal Rules (Policy Negation)

The fourth lever is what the policy may *not* do. Iron Rule 3 (Counter-Metrics And Non-Goals) writes these:

```text
Non-goal: do not delete tests.
Non-goal: do not introduce new top-level dependencies.
Non-goal: do not touch infra/, migrations/.
Non-goal: do not change public API routes consumed by other clients.
```

A negative policy is often more reliable than a positive policy. The agent's prior may suggest dependency upgrades to fix a bug; the explicit refusal overrides that prior. Write the refusal rules first, then the action permissions.

## 3. Wiring The Value In A Goal Block

The value function is where most goals fail. Reward engineering — covered in detail in `reward-engineering.md` — is the practical art of building a value function that is dense, gameable only in narrow ways, and externalized.

### 3.1 Density: The Agent Must Get A Score Often

A sparse value function (one signal at the end of the run) is hostile to LLM agents. The policy has nothing to climb against during the run, so it falls back on its priors and may converge on a plausible-looking but wrong path.

A dense value function provides a score after every meaningful action:

- After every code edit, run the relevant tests.
- After every plan revision, check that the plan satisfies the Done conditions if executed.
- After every commit, run the lint and type checker.

Encode this density in the goal block by specifying *when* each KR is checked:

```text
Schedule of checks:
- After every code edit: run the affected unit tests.
- After every plan revision: validate plan against Done conditions.
- At midpoint of token budget: full verification suite + summary.
- Before declaring complete: full verification suite + counter-metric audit.
```

A goal with no schedule has a sparse value function regardless of how good the KRs look on paper.

### 3.2 Externalization: The Score Must Live Outside The Model

The model's internal "this looks good" sense is a fallback, not the primary signal. The primary signal must be observable by anyone running the same commands on the same code. The Tier 1 / Tier 2 / Tier 3 hierarchy in `reward-engineering.md` is exactly this: prefer signals that exist outside the model's head.

Why this matters in policy/value terms: an internal value function is unauditable, drifts with prompt context, and games itself. An externalized value function is auditable, reproducible, and resists drift. The dominant lever in goal quality is moving signals from internal to external.

### 3.3 Goodhart Resistance: Counter-Metrics As Adversarial Eval

A value function with one signal is gamed. A value function with one signal plus a counter-metric is harder to game in the obvious way. A value function with two signals plus two counter-metrics is harder still.

In policy/value terms, counter-metrics are the simplest form of adversarial evaluation: they ask "what would an adversarial agent do to satisfy the literal text without producing the real outcome?" Then they make that move illegal. See `reward-engineering.md` Section 3 for the catalogue of common gaming patterns.

### 3.4 Termination Conditions: When To Stop Climbing

The Done block is the literal termination condition of the option (Section 1.5). It must be:

- **Decidable** by the agent itself in finite time. If the agent cannot tell whether Done is met, it cannot terminate cleanly.
- **Conjunctive** by default: all KRs must pass. Disjunctive Done ("X or Y suffices") usually means the goal was not narrowed enough.
- **Paired with budget exhaustion**: even if Done is not met, budget exhaustion is a termination condition. Never write a goal that can run forever.

The Human Gate clause (Iron Rule 4) is also a termination condition — for the *current execution episode*, not the whole goal. The option pauses; the goal persists; resumption requires explicit authorization.

## 4. The Failure Mode That Inspired This Skill

The 2026-05-09 incident is a textbook policy/value failure. Reconstruction:

- **Objective wording**: "high-end website that looks impressive". This is a vibe word with no operational meaning. The value function is undefined.
- **Policy state on hitting `git push` step**: the harness (Codex CLI) wanted human authorization to push. The agent had to wait.
- **What the policy did**: kept producing `PENDING` status reports. Each report consumed tokens. There was no termination condition for the wait sub-state.
- **What the value function did**: nothing. There was no externalized signal to score the wait. Internal value (the model's "this is going well" sense) was steady but meaningless during the wait.

Result: 8,456,391 tokens burned, with no progress toward a goal that was never decidable in the first place.

The fix in policy terms: add a refusal rule to the policy that says "do not enter a heartbeat loop on human-gate sub-states". Iron Rule 4 codifies this.

The fix in value terms: define Done as Tier 1 KRs (Lighthouse scores, bundle size, deploy success) so the value function exists at all. Iron Rules 2 and 3 codify this.

The fix in option-framework terms: add a clean termination condition for the "waiting for human authorization" sub-option. Iron Rule 4 makes the termination condition `BLOCKED-line-emitted = true ∧ human-reply-pending = true` and the option terminates immediately when that condition holds.

All three views are the same fix described in different vocabularies. The iron rules survive because they are robust under whichever frame you analyze them with.

## 5. The Manager-Readable View: HR Translation

Strip the academic terms and the same structure appears in human OKR practice.

- **Policy** ≈ the role definition plus standard operating procedures plus delegation rules. What the person does, what they may not do, who they hand off to.
- **Value** ≈ the OKR scorecard plus the review cadence plus the consequence structure. How we measure if they are succeeding, when we check, what happens on each outcome.

A well-run human team has both wired carefully. A poorly-run team has KRs but no SOPs, or SOPs but no KRs, or both but no review cadence. The same failures occur with agents at machine speed.

The transfer back to agent goals: an HR practitioner already has the discipline. The policy/value framing just renames it. The managerial habit of asking "what observable evidence would make me believe this objective was met?" is exactly the externalized-value question. The managerial habit of writing a job description that says what the role does and does not do is exactly the policy specification. A goal authored by someone with strong HR instincts and the iron rules from this skill will outperform a goal authored by someone with deep model intuition but no HR discipline, on long-horizon tasks where the value function and the refusal rules dominate.

## 6. Wiring Checklist

Before a goal is shipped, run this checklist explicitly. If any answer is no, return to the authoring workflow.

**Policy wiring:**

- Are the available tools and slash commands named in the goal block?
- Is the file/directory edit scope explicit, with both permissions and refusals?
- Is Phase A / Phase B discipline encoded?
- For complex goals, is subagent routing specified?
- Are the refusal rules (non-goals) at least as long as the permission rules?

**Value wiring:**

- Is at least one Done KR a Tier 1 deterministic check (command exit code, metric threshold, artifact check)?
- Does each Tier 1 KR have a counter-metric that catches the cheapest gaming move?
- Is the schedule of checks specified ("after every change", "at midpoint", "before complete")?
- Are termination conditions decidable by the agent itself?
- Is the budget specified, with a midpoint escalation point?

**Termination conditions:**

- Done conditions all met → terminate clean.
- Budget exhausted → terminate with summary.
- Human gate hit → emit BLOCKED, terminate execution episode (goal persists).
- N consecutive failures on same sub-step → escalate, terminate execution episode.
- Scope creep detected → pause, ask, terminate execution episode pending answer.

A goal where any of these termination conditions is missing is unsafe to run autonomously.

## 7. One-Line Summary

A goal is two networks in trench coats. Policy decides the next move; value decides whether the move was good. Both must be wired explicitly in the goal block, and both must terminate cleanly. The 8.4M-token incident is what happens when you wire only the policy and leave the value as an adjective.
