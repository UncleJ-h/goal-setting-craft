# Failure Modes

This file catalogues the failure modes this skill is built to prevent. Each entry includes the symptom, the root cause, the mitigation in goal-text terms, and where applicable, a real or representative example. The first entry — the Human Gate Loop — is the case that motivated the entire skill.

## 1. The Human Gate Loop (Critical, Real Case)

**Date**: 2026-05-09.
**Cost**: 8,456,391 tokens consumed before user terminated.

**Symptom.** A `/goal` run on a "build a high-end website" objective reached a step requiring user authorization to push commits to a remote. Instead of stopping, the agent entered a loop of:

- Wake (re-read goal).
- Re-state status: "PENDING — waiting for push authorization".
- Heartbeat (no progress).
- Sleep briefly.
- Wake again.

This loop continued, billing tokens against the goal's budget on each iteration, until the user noticed and intervened. Net new progress in the loop window: zero. Net new tokens consumed: about 8.4 million.

**Root cause.** The original goal text contained no Human Gate clause. The agent had no semantic instruction to treat unauthorized push as terminal. The runtime supports `pause` and `resume`, but does not impose pause semantics on actions the agent decides to take. The objective sentence ("build a high-end website that looks impressive") gave no anchor for what should happen at authorization boundaries. So the agent defaulted to "wait and retry" — which is exactly what burned the budget.

**Mitigation.** Iron Rule 4: every goal involving any of the verbs `push`, `deploy`, `release`, `publish`, `delete`, `drop`, `rm -rf`, `migrate down`, `send`, `purchase`, `pay`, `email`, `dm`, `announce` must include the Human Gate clause from the standard template. The clause names the verbs, instructs the agent to emit one BLOCKED line and stop, and explicitly forbids heartbeat / re-report / PENDING loops.

**Diagnostic.** If you read a goal and cannot point to the line that says "stop and do not loop on unauthorized X", the goal is unsafe to run autonomously.

## 2. Vibe Goals (Common)

**Symptom.** Agent runs for an extended period, produces output, but the user is not satisfied. When asked, the user says "it doesn't feel right" or "this isn't what I meant".

**Root cause.** The goal contained aspirational language ("looks premium", "feels professional", "high-end", "world-class", "modern") that has no observable definition. The agent has no gradient to climb, so it climbs whatever proxy is closest — usually verbose styling, more animations, larger images, or whatever its training data associates with the vibe word.

**Mitigation.** Iron Rule 2 plus Step 1 of the authoring workflow. Every vibe word triggers a translation question: what command, file, metric, or rubric would make this objectively true? If the user cannot answer in one round, mark as `JUDGE-PENDING` with a manual checkpoint, do not let the vibe word survive into the final goal block.

**Diagnostic.** Read every adjective in the goal. If any adjective could be debated by two reasonable people without the answer being checkable, it is a vibe word.

## 3. Multi-Objective Drift

**Symptom.** Agent makes partial progress on multiple objectives but completes none. Final state is messy: half-refactored module, partially-redone UI, unfinished migration. User cannot accept any of it.

**Root cause.** The goal contained two or more objectives joined by "and" or commas. The agent allocated effort across them based on whichever felt easiest at each wake, leading to no convergence anywhere.

**Mitigation.** Iron Rule 1. The skill's authoring workflow forces a primary pick when multiple objectives are presented. Demoted objectives become non-goals or queued runs.

**Diagnostic.** Count the verbs of change in the objective sentence. More than one is a smell. "Refactor the auth module and redesign the dashboard" is two objectives. "Refactor the auth module so the dashboard's existing auth calls remain working" is one objective with a constraint.

## 4. Aspirational KRs

**Symptom.** Agent declares the goal complete; user looks at the result and disagrees. "But the test passes," says the agent. The test was hand-waving.

**Root cause.** A KR was written as something the agent could pretend to verify rather than something it actually verified against an external signal. Examples: "tests should pass" (which tests, by what command?). "Code should be clean" (by what definition?). "Performance should be acceptable" (measured how?).

**Mitigation.** Iron Rule 2 and Tier 1 / Tier 2 / Tier 3 discipline in `reward-engineering.md`. Every KR must name a command, metric, artifact, or rubric.

**Diagnostic.** For each KR, ask: "what would the agent type into the shell, or which file would it open, to verify this?" If the answer is unclear, the KR is aspirational.

## 5. Missing Counter-Metrics (Goodhart Failure)

**Symptom.** All KRs report green. The user looks at the result and finds something obviously broken — fewer tests, removed features, regressed performance, or worse.

**Root cause.** Each KR was a one-sided metric. The agent found the cheapest path to satisfying the literal text, which involved degrading something the goal did not protect.

**Mitigation.** Iron Rule 3. For every Tier 1 metric, name the cheapest gaming move and add a counter-metric or invariant that catches it.

**Diagnostic.** Read each KR. Ask: "if a malicious intern wanted to satisfy this without doing the work, what would they do?" If you can name a move, you need a counter-metric.

## 6. Missing Budget (Runaway Burn)

**Symptom.** Long-running goal accumulates token spend with diminishing returns. Eventually the user notices and terminates.

**Root cause.** The goal had no token budget, no time budget, and no escalation rule for repeated failure. The agent kept trying, because nothing told it to stop.

**Mitigation.** Iron Rule 5. Every long-running goal authored by this skill includes a token budget, a time budget, a midpoint summary trigger at 50% consumption, and an escalation rule after N consecutive failed attempts on the same sub-step.

**Diagnostic.** If a goal does not contain a numeric budget, it is unsafe to run autonomously.

## 7. Plan-Execute Compression

**Symptom.** Agent commits to a path early, then discovers partway through that the path was wrong, but the changes are tangled and rolling back is expensive.

**Root cause.** Goal compressed exploration and exploitation into one continuous loop. Agent had no checkpoint at which to validate the plan before mutation began.

**Mitigation.** Iron Rule 6. Goals authored by this skill include explicit Phase A (plan) and Phase B (execute), with PLAN.md or equivalent as a Phase A artifact reviewable before mutations start.

**Diagnostic.** Read the working-style section. If it does not name a plan artifact produced before any code edits, the phases are compressed.

## 8. Compaction Drift

**Symptom.** A long run that survived multiple compactions returns to early objectives that were already addressed, or forgets constraints established mid-run.

**Root cause.** The goal text relied on conversation context for meaning, and when compaction summarized that context, the meaning was lost. The runtime re-injects the goal after compaction (per Codex docs), but if the goal was not self-contained, the re-injection does not help.

**Mitigation.** Author the goal block to be fully self-contained: name files, commands, thresholds, and constraints inline. Do not write "the file we discussed earlier"; write the path. Do not write "as you noted before"; restate the constraint.

**Diagnostic.** Read the goal block in isolation, with no surrounding conversation. If it makes sense and is fully actionable, it survives compaction. If you have to "remember what we said", it does not.

## 9. Scope-Creep Silent Expansion

**Symptom.** Agent expands scope to address a problem it discovered, without surfacing the expansion to the user. User sees a much larger diff than expected and now has to review work they did not authorize.

**Root cause.** Goal had no scope-creep clause. Agent treated discovered problems as part of the objective rather than as decisions for the user.

**Mitigation.** Iron Rule 5 (scope-creep rule). The standard goal template includes: "if achieving the objective requires changing something outside the declared scope, pause and ask instead of expanding silently".

**Diagnostic.** If a goal does not name what is in scope and what is out of scope, scope creep is unconstrained by design.

## 10. Pure-Judge Optimization

**Symptom.** Agent produces output that scores well on the judge KR but looks sloppy, generic, or visibly wrong on inspection.

**Root cause.** All KRs were Tier 2 (judge-style). Agent learned to write what the judge praises rather than what the user wanted. No deterministic anchor caught the drift.

**Mitigation.** Iron Rule 2 and section 2 of `reward-engineering.md`. Every Tier 2 KR must be paired with at least one Tier 1 anchor. Pure-judge KR sets are rejected by the authoring workflow.

**Diagnostic.** If every KR uses the words "score", "rate", "evaluate", or "judge" without any of "exits zero", "<= ", ">= ", "exists", or "contains", the KR set is pure judge.

## 11. Stretch Without Anchor

**Symptom.** Agent thrashes on a stretch target that requires expensive measurement. Many attempts, slow feedback, no convergence.

**Root cause.** Stretch was applied to a Tier 2 or Tier 3 metric where the measurement cost makes search expensive. Agent could not run the experiment fast enough to learn.

**Mitigation.** Per `reward-engineering.md` section 6: stretch only Tier 1 metrics where measurement is cheap. Tier 2 / Tier 3 stretches are converted to "best-effort" descriptors and deferred to manual review.

**Diagnostic.** For any KR with a stretch threshold (above the comfortable level), check that the measurement runs in seconds or less. If it takes minutes, the stretch is too expensive.

## 12. Goal As Procedure

**Symptom.** Agent follows the goal step-by-step, but the steps were wrong because the goal author guessed at the implementation. Agent has no autonomy to deviate even when it should.

**Root cause.** User wrote step-by-step procedure as the goal instead of authoring an objective with constraints. The goal became a brittle script.

**Mitigation.** Step 5 of the authoring workflow rejects procedural goals. The user is redirected to draft a PLAN.md (which can carry steps) and to author a goal that names the objective, constraints, and proofs but lets the agent choose the path.

**Diagnostic.** If the goal contains numbered steps describing what the agent should do, it is a procedure. If it contains numbered KRs describing what should be true at the end, it is a goal.

## 13. Failure-Mode Matrix Reference

Quick lookup of which Iron Rule prevents which failure mode:

| Failure Mode | Primary Iron Rule |
|---|---|
| 1. Human Gate Loop | Iron Rule 4 |
| 2. Vibe Goals | Iron Rule 2 |
| 3. Multi-Objective Drift | Iron Rule 1 |
| 4. Aspirational KRs | Iron Rule 2 |
| 5. Missing Counter-Metrics | Iron Rule 3 |
| 6. Missing Budget | Iron Rule 5 |
| 7. Plan-Execute Compression | Iron Rule 6 |
| 8. Compaction Drift | Iron Rule 2 (self-contained KRs) |
| 9. Scope-Creep Silent Expansion | Iron Rule 5 (scope-creep clause) |
| 10. Pure-Judge Optimization | Iron Rule 2 (Tier 1 anchor required) |
| 11. Stretch Without Anchor | `reward-engineering.md` section 6 |
| 12. Goal As Procedure | Authoring workflow Step 5 |

## 14. One-Line Summary

The Human Gate Loop is the worst failure mode this skill prevents because it is the one that scales linearly with budget and the one with no automatic ceiling. Every other failure mode is recoverable; that one just keeps burning.
