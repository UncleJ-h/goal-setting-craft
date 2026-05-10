# validate-goal: Pre-Flight Checklist

This is the validator the authoring workflow runs against a drafted goal block in Step 5. It is intentionally implemented as a Markdown checklist rather than as executable code, because the validation is semantic (does the goal meet the iron rules?) rather than syntactic (does it parse?). A future iteration may add a Node or Python script that performs heuristic checks, but the checklist is the contract.

Run the checklist against the rendered goal block. Any FAIL must be addressed before invoking the goal.

## Iron Rule 1: One Objective Only

- [ ] The Objective field contains exactly one declarative sentence.
- [ ] The Objective field uses exactly one verb of change (ship / refactor / migrate / fix / harden / instrument / publish).
- [ ] If multiple objectives were originally proposed, demoted ones appear in non-goals or queued for separate runs.

FAIL if any check is unchecked. The most common failure here is a sentence joined by "and" that smuggles in a second objective.

## Iron Rule 2: KR = Proof, Not Aspiration

- [ ] Every Done-when entry has at least one of: a named command, a metric with threshold and source, an artifact existence-and-content check, or a judge-style rubric with threshold.
- [ ] No Done-when entry uses unmodified vibe adjectives (premium, world-class, modern, professional, impressive, beautiful, clean, elegant, optimal).
- [ ] At least one Done-when entry is Tier 1 (deterministic command or metric).
- [ ] If any Done-when entry is Tier 2 (judge-style), the rubric is named explicitly with criteria, the judge is named (which model + prompt), and the threshold is a number.
- [ ] If any Done-when entry is Tier 3 (manual checkpoint), it is flagged as JUDGE-PENDING or HUMAN-CHECKPOINT and the agent has been instructed not to self-complete.
- [ ] The Done-when block is self-contained (does not require reading earlier conversation to interpret).

FAIL if any check is unchecked.

## Iron Rule 3: Counter-Metrics And Non-Goals

- [ ] At least one counter-metric is present (a quantity that must not get worse).
- [ ] At least one non-goal is present (a refusal rule about what the agent must not do).
- [ ] A rollback path statement is present.
- [ ] For each Tier 1 metric, the cheapest gaming move was considered, and either a counter-metric or an invariant exists to catch it.

FAIL if any check is unchecked. The most common failure is a goal that lists positive metrics but no counter-metrics, leaving the agent free to satisfy them at the expense of unprotected dimensions.

## Iron Rule 4: Human Gate = Hard Pause

- [ ] The Human Gate clause is present.
- [ ] The clause names at minimum these verbs (or domain equivalents): push, deploy, release, publish, delete, drop, rm -rf, migrate down, send, purchase, pay, email, dm, announce.
- [ ] The clause prescribes exactly one BLOCKED status line on triggering.
- [ ] The clause explicitly forbids heartbeat, re-report, PENDING loops, and polling.
- [ ] The clause prescribes resumption only on explicit human authorization that names the action.
- [ ] The clause prescribes clean termination if no authorization arrives within budget.

FAIL if any check is unchecked. This is the rule that matters most under failure; the 8,456,391-token incident occurred because every check on this rule was missing.

## Iron Rule 5: Budget And Escalation Rules

- [ ] A token budget is specified as a numeric value.
- [ ] A time budget is specified as a numeric wall-clock value.
- [ ] A midpoint summary trigger is specified (typically at 50% of either budget).
- [ ] A failure-budget escalation rule is specified (after N consecutive failed attempts on the same sub-step, pause and escalate).
- [ ] A scope-creep rule is specified (pause and ask if the objective requires changing something outside declared scope).
- [ ] An ambiguity rule is specified (pause and ask if two success criteria conflict).

FAIL if any check is unchecked.

## Iron Rule 6: Plan-First, Execute-Second

- [ ] The Working Style section names a Phase A planning artifact (PLAN.md or equivalent).
- [ ] The Working Style section names a Phase B execution discipline (one focused change at a time, rerun proofs after each meaningful change, update progress log).
- [ ] The Working Style section explicitly forbids batch edits across unrelated areas.
- [ ] The Working Style section explicitly forbids speculative refactors.

FAIL if any check is unchecked.

## Final Output Specification

- [ ] The Final Output section enumerates concrete deliverables (branch, PLAN.md, progress.log, before/after metrics, screenshots if applicable, deploy URL if applicable, remaining risks).
- [ ] The Final Output section is specific enough that the agent could produce a complete report without further clarification.

FAIL if any check is unchecked.

## Self-Containedness

- [ ] The goal block can be read in isolation (no surrounding conversation context required) and is fully actionable.
- [ ] Every file path mentioned is concrete (no "the file we discussed earlier").
- [ ] Every threshold mentioned has a number (no "reasonable", "acceptable", "modern").
- [ ] Every command mentioned is a literal command the agent can run (no "the test command").

FAIL if any check is unchecked. Self-containedness is what makes a goal survive Codex's compaction without losing intent.

## Output Format

After running the checklist, report in the following format:

```
goal-setting-craft validate-goal report
========================================
Iron Rule 1 (One Objective Only):       PASS / FAIL — [details]
Iron Rule 2 (KR = Proof):               PASS / FAIL — [details]
Iron Rule 3 (Counter-Metrics):          PASS / FAIL — [details]
Iron Rule 4 (Human Gate):               PASS / FAIL — [details]
Iron Rule 5 (Budget & Escalation):      PASS / FAIL — [details]
Iron Rule 6 (Plan-First):               PASS / FAIL — [details]
Final Output Specification:             PASS / FAIL — [details]
Self-Containedness:                     PASS / FAIL — [details]

Overall: SHIPPABLE / NEEDS-REVISION
Blocking issues:
  - [issue 1]
  - [issue 2]
Non-blocking suggestions:
  - [suggestion 1]
```

A goal is SHIPPABLE only if all eight sections PASS. A single FAIL on any of the iron-rule sections blocks shipping.

## When To Override

The only legitimate reason to ship a goal that fails this checklist is when the run is exploratory and the user has explicitly accepted the risks. In that case, prepend the goal block with a comment line: `# EXPLORATORY: this goal does not pass validate-goal; risk accepted by [user] on [date]`.

Do not silently ship a failing goal. The whole point of this skill is to make goal failures legible at the design phase, when they are cheap, rather than at the run phase, when they are not.

## One-Line Summary

Eight checks. All eight must pass. The one that prevented the most damage in 2026-05-09 is Iron Rule 4 — confirm it twice.
