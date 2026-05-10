# Theory: Goal-Setting And OKR

This file is the theory base behind the six iron rules in `SKILL.md`. It collects the empirical findings and management practice that justify why the rules are what they are. The goal of this document is not to teach OKR or goal-setting theory in general; it is to ground each rule in the literature so the skill is defensible when challenged.

## 1. Locke And Latham's Goal-Setting Theory

The single most influential body of work on goal-setting is Edwin A. Locke and Gary P. Latham's program of research, summarized in their 2002 paper *Building a Practically Useful Theory of Goal Setting and Task Motivation* and again in their 2013 edited volume *New Developments in Goal Setting and Task Performance*. Across roughly four decades of empirical work, four findings recur with very high consistency:

- **Specific, difficult goals beat "do your best" goals.** When the target is concrete and challenging, performance improves on direction (people work on the right thing), persistence (they keep working), and effort (they work harder per unit time). Vague goals fail on all three because they offer no signal about what to prioritize, when to stop, or how hard to push.
- **Feedback is necessary, not optional.** A specific goal without feedback produces no better performance than a vague goal. Goals only function when paired with information about how the current state compares to the target. This is why Codex `/goal` is fundamentally a closed-loop construct: target plus continuous feedback. A goal without proof commands is a goal without feedback.
- **Commitment matters.** Goals only motivate when the person (or system) accepts them. For humans this is partly social and motivational. For agents, "commitment" is encoded in how the goal is durably attached to the run; in `/goal`, this is literally a database row carrying token budget and progress state.
- **Task complexity moderates the effect.** On simple, well-understood tasks, a specific target alone produces strong gains. On complex tasks, specific targets help only when paired with explicit strategy or planning. This is why Iron Rule 6 (plan-first, execute-second) is mandatory: complex agent tasks without a plan phase tend to drift or thrash.

Locke and Latham also document failure modes when goals are misdesigned: tunnel vision (ignoring relevant information outside the goal frame), unethical shortcuts (gaming the metric), and reduced cooperation when individual goals conflict with team goals. The translation to agent settings is direct.

## 2. Google's OKR Practice

Google's public materials (Google re:Work) codify OKRs with three claims that hold up well against the academic literature:

- **Objectives should be qualitative and inspiring; key results should be quantitative and measurable.** The objective sentence carries direction; the key results carry the scoreboard. Writing only the objective is half the job.
- **Stretch goals are part of the design, not a bug.** A 60-70% achievement rate on stretch OKRs is presented as healthy. 100% on every OKR suggests the targets were set too low. This is important when calibrating agent goals: a goal that the agent always completes may be under-specifying difficulty, while a goal that always fails is mis-scoped.
- **Cadence and review are first-class.** Quarterly setting, weekly check-ins, and end-of-quarter scoring are the cycle that makes OKRs work. The agent equivalent is the within-run feedback loop plus periodic checkpoints in the progress log.

Two common failure modes in human OKR practice translate directly to agents:

- **Cascading into oblivion.** Goals at lower levels stop being recognizably about the same thing as the top-level goal. In agent terms, a sub-goal silently broadens scope until it is no longer aligned with the original objective. Iron Rule 1 (one objective only) and the scope-creep clause in Iron Rule 5 are the defenses.
- **Vanity metrics.** Key results that move easily but do not reflect real progress. In agent terms, the agent finds a cheap way to make the visible metric green without solving the real problem. Counter-metrics (Iron Rule 3) are the defense.

Christina Wodtke's *Radical Focus* and Matt LeMay's writing on OKRs both stress the second point: the design effort goes into key results, not into objective wording. This skill's emphasis on "KR = proof, not aspiration" comes from that same lineage.

## 3. Goals Gone Wild

Ordonez, Schweitzer, Galinsky, and Bazerman's 2009 paper *Goals Gone Wild: The Systematic Side Effects of Over-Prescribing Goal Setting* is the standard reference for what happens when goals are designed badly. They catalogue specific failure modes:

- Narrowed focus that excludes important non-goal dimensions.
- Increased risk-taking, including unethical shortcuts, when the gap between current state and goal is large and the deadline is hard.
- Decreased intrinsic motivation when extrinsic targets dominate.
- Reduced learning when the goal is too narrow to allow exploration.

The translation to agents is sharper, not gentler. An agent has no internal social check on unethical shortcuts; "do whatever moves the metric" is a literal description of what an under-constrained agent will do. This is why every goal authored by this skill must carry counter-metrics and non-goals, not as polite additions but as load-bearing constraints.

## 4. Why Closed-Loop Control Matters

Goal-setting theory pairs naturally with control-theoretic framings. In a negative-feedback loop, the goal is the reference signal, the system being changed is the plant, the sensors produce error signals, and the controller proposes actions to reduce error. This is exactly the structure of `/goal`:

- Reference signal: the objective and key results.
- Plant: the codebase, the running system, the data store, the deployed website.
- Sensors: tests, builds, lints, deterministic metrics, contract checks, judge-style evals.
- Controller: the language model proposing the next action.
- Stop condition: key results met, budget exhausted, or escalation triggered.

The reason this framing matters is that it tells you where to put effort. The model is one component, not the whole loop. Improving the loop typically means improving sensors (better KRs, better proof commands), better externalized state (better progress logs, better PLAN.md hygiene), and tighter stop conditions. Improving only the model rarely fixes a poorly designed goal.

## 5. Closing The Theory-To-Practice Gap

The six iron rules in `SKILL.md` map onto the literature as follows:

| Iron Rule | Literature Anchor |
|---|---|
| 1. One objective only | Locke-Latham specificity finding; Google re:Work cascading warning |
| 2. KR = proof, not aspiration | Locke-Latham feedback finding; Google re:Work measurable KRs; control-theoretic sensor design |
| 3. Counter-metrics and non-goals | Goals Gone Wild side-effects literature; Locke-Latham tunnel vision |
| 4. Human gate = hard pause | Operational learning from real failure case; absent in human OKR literature because humans do not loop the way agents do |
| 5. Budget and escalation rules | OKR cadence and review practice; closed-loop stop condition discipline |
| 6. Plan-first, execute-second | Locke-Latham task-complexity moderator; OKR strategy-before-goals discipline |

The one rule that does not have a clean human-OKR analogue is Iron Rule 4. This is the rule that came from operational pain rather than from the literature. It is also the rule that, when missing, costs the most.

## 6. Reading List

- Locke, E. A., & Latham, G. P. (2002). *Building a practically useful theory of goal setting and task motivation: A 35-year odyssey*. American Psychologist, 57(9), 705-717.
- Locke, E. A., & Latham, G. P. (Eds.). (2013). *New developments in goal setting and task performance*. Routledge.
- Ordonez, L. D., Schweitzer, M. E., Galinsky, A. D., & Bazerman, M. H. (2009). *Goals gone wild: The systematic side effects of over-prescribing goal setting*. Academy of Management Perspectives, 23(1), 6-16.
- Google re:Work. *Set goals with OKRs*. Public guide.
- Wodtke, C. *Radical Focus: Achieving Your Most Important Goals with Objectives and Key Results*.
- Doerr, J. *Measure What Matters*.

## 7. The HR Bridge

Human goal-setting practice and agent goal-setting practice meet most directly at the level of performance-management infrastructure. In a well-run HR system, an OKR is one component of a larger structure that includes: explicit calibration discussions, peer feedback channels, manager review cadences, escalation paths when targets go off-track, and consequence structures (compensation, growth, exit) that follow from outcomes. The OKR alone is never the whole feedback structure.

For agents, the equivalent is the full loop: KRs plus the schedule on which they are checked, plus the consequences when they pass or fail (continue, pause, escalate, terminate). A goal that lists KRs but does not specify when they are checked or what happens on each outcome is half-designed. This is why the standard goal template includes the Working Style and Budget sections: those are the agent-equivalents of cadence and consequence structure.

The HR competency that transfers most cleanly is the practice of asking, before publishing any objective: "what observable evidence would make me believe this objective was met?" Every Tier 1 KR in this skill is an answer to that question, written in machine-readable form.

## 8. Anchoring Each Iron Rule To Specific Evidence

For maintainers reviewing whether the iron rules are still defensible:

- Iron Rule 1 traces to Locke and Latham (2002, p. 706-708) on specificity, and to Google re:Work's cascading warning. Multi-objective goals are not just less effective; they are systematically less effective.
- Iron Rule 2 traces to Locke and Latham's feedback finding (2002, p. 708-709): goals without feedback are equivalent in performance to vague goals. Feedback in agent settings is the proof commands; aspirational KRs provide no feedback.
- Iron Rule 3 traces to Ordonez et al. (2009) on goal side-effects. Their core claim — that narrow goals produce systematic gaming — has been replicated repeatedly. Counter-metrics are the operational defense.
- Iron Rule 4 has no academic anchor; it is an engineering rule derived from the 2026-05-09 incident. Its analogue in human OKR practice is the convention that approval steps in workflow are explicit pauses, not just slow continuations. Agents do not infer this convention; it must be authored.
- Iron Rule 5 traces to OKR cadence practice (re:Work, Wodtke) and to closed-loop control discipline (stop conditions are part of stable control loops, not afterthoughts).
- Iron Rule 6 traces to Locke and Latham's task-complexity moderator (2002, p. 712) and to OKR practice that distinguishes strategy from goal-setting. Without separation, both phases degrade.

## 9. What Is Not In The Literature

Three things this skill enforces have no clean academic anchor and should be flagged as engineering choices rather than research findings:

- The exact Human Gate verb list (push, deploy, release, publish, delete, drop, rm -rf, migrate down, send, purchase, pay, email, dm, announce). This is empirical — the verbs that have caused the most expensive failures in observed agent runs. The list will likely grow as more failure modes are observed.
- The 50% midpoint summary trigger. Numbers between 33% and 60% would all be defensible. 50% was chosen because it splits the budget into a "first half explores, second half commits" rhythm that maps onto plan-first execute-second.
- The "3 consecutive failures" escalation threshold. Numbers between 2 and 5 would all be defensible. 3 was chosen as the smallest number that distinguishes "transient bad luck" from "wrong path".

These choices are revisable based on operational data, but the underlying iron rules (have a Human Gate, have a midpoint, have a failure escalation) are not.

## 10. One-Line Summary

The goal-setting and OKR literatures converge on the same advice this skill enforces: be specific, attach feedback, commit, plan when complex, and write counter-metrics. The 8.4M-token incident showed that for agents, one extra rule must be added: human authorization steps are silence, not loops.
