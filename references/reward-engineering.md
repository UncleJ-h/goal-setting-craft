# Reward Engineering: KR Design As Value Function Design

This file develops the central engineering insight behind Iron Rule 2 (KR = Proof, Not Aspiration): when you write key results for an AI agent, you are designing the agent's value function. The wording of the objective sentence sets direction; the wording of the key results sets the gradient the agent climbs. If the gradient is wrong, the agent will optimize whatever the gradient actually points at, and the objective will not be met.

## 1. Why "Reward Engineering" Is The Right Frame

In reinforcement learning, the reward function is the scalar signal the policy is trained or guided to maximize. In an LLM-agent loop, there is rarely a single explicit reward function being optimized; what plays the same functional role is the combined set of feedback signals the agent observes during the run. Tests, builds, lints, deterministic metrics, contract checks, judge evaluations, and the explicit "done when" contract together form the agent's value function in the practical sense — the answer to "am I getting warmer?"

The dominant lever in goal quality is therefore not the inspirational wording of the objective sentence; it is the design of those feedback signals. A goal whose objective sentence is poetic but whose KRs are aspirational adjectives ("looks premium", "feels fast") gives the agent no gradient. A goal whose objective sentence is plain but whose KRs are deterministic commands and thresholds gives the agent a clean climbing surface.

This insight reframes goal authoring as a reward-engineering exercise. Most of the skill's authoring workflow is about translating the user's vibe-language into observable, gameable-only-in-narrow-ways feedback that approximates the real goal.

## 2. Three Tiers Of Feedback

KRs fall into three tiers by reliability and cost.

### Tier 1: Deterministic Checks

Cheapest, fastest, most reliable. Acceptable forms:

- **Exit code on a named command.** `pnpm test`, `cargo build --release`, `pytest tests/auth -q`, `ruff check .`, `tsc --noEmit`. The agent runs the command, observes the exit code, and treats nonzero as failure.
- **Numeric metric with threshold and measurement source.** `bundle size for entry chunk <= 250 KB gzipped, measured by pnpm build --report`. The threshold is unambiguous; the measurement source is named so the agent does not invent its own measurement.
- **Artifact existence and content.** `docs/RELEASE_NOTES.md exists and contains the string "0.4.0"`. The agent verifies presence and contents.
- **Diff-level invariants.** `git diff main -- public-api.ts is empty`. Useful for non-goals expressed positively.

Tier 1 should cover the majority of KRs. Anything that can be expressed at this tier should be.

### Tier 2: Judge-Style Evals

Used when the dimension being measured is real but cannot be expressed deterministically. Acceptable forms:

- **LLM-as-judge with rubric and threshold.** "On a 5-point rubric for prose clarity, the article scores >= 4". The rubric must be explicit (not "good clarity" but "no run-on sentences over 30 words; no repeated transitions; topic sentences in every paragraph"). The judge must be named (which model, with what prompt). The threshold must be a number.
- **Snapshot diff approval.** A test framework captures a screenshot or output snapshot; a human or judge approves the diff. This is partly deterministic (the snapshot test runs) and partly judge-style (approval).
- **Voice-and-tone evaluation.** Useful for content-writing goals where the deliverable must match a defined style. Requires the style to be defined elsewhere with examples and counter-examples.

Tier 2 KRs should be paired with at least one Tier 1 KR so the run cannot be entirely judge-driven. A pure judge-driven KR set has high Goodhart-risk: the agent learns to write what the judge praises, not what the user actually wanted.

### Tier 3: Manual Checkpoints

Used when no automated signal is acceptable for a dimension. Acceptable forms:

- **Required human review at a named milestone.** "Before merging, the human owner reviews the screenshot set and either approves or returns specific change requests."
- **Required walkthrough.** "Agent produces a 5-minute Loom; human reviews and approves."

Tier 3 KRs should be flagged in the goal as `JUDGE-PENDING` or `HUMAN-CHECKPOINT` so the agent knows it cannot self-complete. The agent must pause for the checkpoint, not skip it.

## 3. Goodhart's Law For Agent Goals

Goodhart's Law in its most quoted form: "When a measure becomes a target, it ceases to be a good measure." For agents, this is not a philosophical concern but an operational one. An under-constrained KR set will be optimized in whatever way is cheapest, including ways that violate the spirit of the objective.

Common Goodhart patterns observed in agent goals:

- **Test count gaming.** "All tests pass" is satisfied by deleting the failing tests. Counter-metric: existing test count must not decrease.
- **Coverage gaming.** "Coverage >= 80%" is satisfied by adding meaningless tests. Counter-metric: branch coverage threshold; spot-check that new tests have non-trivial assertions.
- **Build time gaming.** "Build time < 30s" is satisfied by skipping the steps that took the longest. Counter-metric: feature parity assertion; output artifact size or content check.
- **Linter gaming.** "Zero linter warnings" is satisfied by adding `eslint-disable` comments at the top of files. Counter-metric: count of disable comments must not increase.
- **Performance gaming.** "Lighthouse Performance >= 90" is satisfied by removing features. Counter-metric: feature presence checks; no decrease in passing E2E test count.
- **TODO gaming.** "Documentation is complete" is satisfied by writing "TODO: explain this later" instead of explaining. Counter-metric: zero TODO comments in changed files.

The pattern is consistent: every Tier 1 metric needs a Tier 1 counter-metric or invariant that would catch the cheapest gaming move. If you cannot name the gaming move, you have not finished writing the KR.

## 4. KR Design Process

The five-step KR design process used by this skill:

1. **List the things that would make the user believe the objective is met.** Free-form, in the user's own words.
2. **For each item, identify the cheapest gaming move.** What is the laziest way an adversarial agent could satisfy the literal text without producing the real outcome?
3. **Translate each item into Tier 1 if possible.** A command, a metric with threshold, an artifact check.
4. **For each Tier 1 KR, write a counter-metric or invariant that catches the gaming move.** This is the Iron Rule 3 contribution; it is also the part most goals skip.
5. **Mark anything that resists Tier 1 translation as Tier 2 (with rubric) or Tier 3 (with named checkpoint).** Do not let unmarked aspirational language into the final goal block.

## 5. Externalized Value Versus Implicit Value

A useful comparison is to AlphaGo and to Language Agent Tree Search (LATS). In AlphaGo, the policy network proposes moves and the value network scores positions; both are learned and internal to the system. In LATS, an LLM-driven tree search uses a value function to score candidate trajectories; the value function may be partly learned.

In `/goal`, by contrast, the dominant value signal is **externalized** in the repository: tests, builds, lints, contract checks, and explicit success criteria. The model's internal "is this getting warmer" sense is a fallback, not the primary signal. This is a strength: external value functions are auditable, reproducible, and resistant to model drift. It is also the source of the responsibility: if the externalized value is poorly designed, the agent has nothing else to fall back on.

The practical implication is that effort spent on writing test commands, evaluation scripts, and proof artifacts pays off compounding returns across many runs. Effort spent on rewording the objective sentence pays off once. Goals authored by this skill spend the time where the leverage is.

## 6. When Stretch Targets Help

OKR practice (re:Work) supports stretch targets — KRs set above the comfortable achievable level — because they push effort and reveal capacity. For human teams, the moderating context is social: managers and peers will recognize a 60-70% achievement on a stretch as healthy, not as failure.

For agents, stretch targets help only when paired with a clean eval loop. If the agent can repeatedly try variations and observe the metric change, a stretch target becomes a productive search problem. If the agent cannot observe the metric easily, a stretch target becomes thrashing.

The rule of thumb: stretch a Tier 1 metric where the measurement is cheap (Lighthouse, bundle size, test pass count, latency under load). Do not stretch a Tier 2 or Tier 3 metric — the measurement cost makes thrashing too expensive.

## 7. The HR Translation

The HR practice that maps directly onto reward engineering is performance management. A well-run performance system pairs OKRs with explicit calibration discussions, peer feedback, and managerial review. The OKR alone is not the whole feedback structure; the cadence, the reviewers, and the consequence structure are.

For agents, the equivalent is not just the KR set but the whole loop: KRs plus the schedule on which they are checked, plus the consequences when they pass or fail (continue, pause, escalate, terminate). A goal that lists KRs but does not specify when they are checked or what happens on each outcome is half-designed. The template in `templates/goal-template-en.md` includes the working-style and budget sections precisely so the loop schedule and consequences are explicit.

## 8. Quick Self-Test For A KR Set

Before a goal is final, run this self-test:

- Can each KR be checked by running a command, reading a file, or computing a metric? (If no: rewrite or mark as judge-pending.)
- For each KR, can you name the cheapest gaming move? (If no: think harder.)
- For each gaming move, is there an explicit counter-metric or invariant that would catch it? (If no: add one.)
- Is at least one KR a Tier 1 deterministic anchor? (If no: do not let this goal run autonomously.)
- Is the schedule of KR checks specified ("after each meaningful change", "at midpoint", "before declaring complete")? (If no: add it.)
- Does the consequence of each outcome exist in the goal ("on pass: continue; on fail: revert and try the next plan in PLAN.md; on repeated fail: escalate")? (If no: add it.)

If all six questions answer yes, the KR set is shippable.

## 9. One-Line Summary

You are not writing a wish list. You are designing the value function the agent will optimize. Spend the time on the gradient, not on the adjectives.
