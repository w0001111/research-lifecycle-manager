# Reviewer Interface

Keep two authorities separate:

- The Reviewer determines whether a research deliverable is correct, sufficient, and submission-ready.
- The Research Lifecycle Manager determines stage, milestones, iteration route, priority, debt, transitions, and locks.

## Request stage-relevant evidence

Supply the Reviewer with:

- current stage and exact exit conditions;
- locked upstream scope and Project Vision;
- active milestone and deliverables being checked;
- available evidence boundary;
- previously unresolved stage-relevant issues;
- artifact version and iteration identifier.

Ask whether a blocking correctness or sufficiency issue remains. Do not ask the Reviewer to choose the stage, set milestones, manage priority, classify lifecycle rollback, activate debt, or unlock prior work.

Use `$research-readiness-reviewer` when it applies to manuscript or submission maturity. Use an appropriate qualified expert review for early-stage or artifact-specific correctness outside that Skill's evidence boundary. Mark a required quality gate `Unverified` when evidence is unavailable.

## Consume output without importing scores

Extract only:

- reviewed artifact version and evidence scope;
- stable Reviewer issue IDs and current status;
- explicit correctness, sufficiency, or readiness conclusion;
- required remedy and the artifact it changes;
- review confidence or missing evidence;
- marginal-benefit band and acceptance-risk reduction for candidate revisions when reported;
- active research freeze or stop state when relevant.

Do not copy a Reviewer score, score band, rubric, priority list, maturity percentage, or acceptance estimate into lifecycle readiness or checklist Completion. Persist only the comparable conclusion, issue identity, confidence, marginal-benefit band, acceptance-risk reduction, and freeze/stop state needed for the investment decision.

Treat Reviewer evidence as comparable only when it matches the current problem, model, algorithm, evidence set, manuscript version, target venue, and relevant iteration boundary.

## Reclassify for lifecycle control

Do not equate Reviewer severity with lifecycle severity. Reviewer severity describes quality or acceptance impact; `S0–S3` describes scope of lifecycle contract affected.

For each actionable Reviewer issue:

1. Preserve its Reviewer ID as `Source ID`.
2. Reconcile by root cause, then assign or reuse a stable lifecycle issue ID when persistence is active; never duplicate the same issue across Reviewer rounds.
3. Identify the earliest affected Stage.
4. Classify `S0 Cosmetic`, `S1 Local`, `S2 Structural`, or `S3 Fundamental` from the lifecycle impact.
5. Determine whether the smallest sufficient remedy changes a locked semantic contract.
6. Route to Internal Iteration, External Rollback Pending, Research Debt, or Rejected.
7. Apply the Priority Guard before changing Next Priority.
8. Send only an Accepted candidate to the Research Investment Controller before creating a commitment.

After one Reviewer-derived remedy receives `Invest Now` or `Conditional Go`, give only that commitment to the Execution Planner in Execute mode or on explicit request. Do not convert the Reviewer's complete issue inventory or priority list into parallel execution tasks.

## Support investment decisions

Request Reviewer or qualified expert evidence when a decision depends on manuscript or venue consequences that lifecycle evidence cannot establish, including whether simulation-only evidence is adequate, whether a revision remains submission-blocking, or whether additional work has negligible marginal value.

- Use the Reviewer's workload, marginal-benefit, and acceptance-risk-reduction bands as evidence.
- If no comparable review exists, set acceptance-risk reduction to `Unverified`; do not guess a score increase or acceptance probability.
- Let early-stage gate leverage and information value justify valid work even when manuscript review is premature.
- Apply a Reviewer provisional freeze or formal stop as a hard upper constraint on research investment.

Typical routes:

- grammar or formatting: S0, internal correction when relevant;
- localized explanation or isolated conforming bug: S1, internal iteration;
- missing required baseline, ablation, or robustness evidence during Stage 4: usually S2, internal Stage 4 iteration;
- wrong locked theory or physical model discovered later: S3, rollback pending to Stage 2;
- wrong locked research problem or novelty boundary: S3, rollback pending to Stage 1.

An S3 issue discovered in its own active stage remains internal rework when no earlier lock changes. Severity alone never unlocks or rolls back a stage.

Keep the lifecycle issue `Open` while the defect remains, `Resolved` after a remedy but before comparable verification, `Closed` only after verification, and `Reopened` if later evidence reintroduces the same root cause.

## Update the exit gate

- Map an unresolved stage-relevant issue to `Not Ready` when it makes an exit condition fail.
- Map missing or non-comparable required review evidence to `Unverified`.
- Map an explicit no-blocker conclusion to the relevant met exit condition; verify every other exit condition separately.
- Show only the critical blocker in the default Autopilot response; list at most three active exit blockers in Full Audit.
- After a fix, request re-review only when the artifact or decisive evidence changed.

Internal review loops may repeat:

`Reviewer → lifecycle classification → one fix → verification → Reviewer if needed → gate reassessment`

Do not treat repeated review as rollback while the active stage and locked contracts remain unchanged.

## Handle locked-stage conflicts

A Reviewer finding never unlocks a stage.

When the remedy changes a locked deliverable:

1. Identify the earliest affected locked stage.
2. Evaluate rollback cost, stage-gate leverage, information value, alternatives, and failure consequence through the Research Investment Controller.
3. Reject a low-value rollback proposal.
4. For a necessary rollback, set `External Rollback Pending`, stop downstream work, and make explicit user authorization the Next Priority.
5. Pause the current milestone while the decision is pending.
6. Do not implement the remedy before authorization.

Treat a Reviewer research freeze or formal stop as an additional prohibition. Apply the stricter constraint while keeping lifecycle locks independent.

## Prevent circular control

Do not request re-review merely because the stage is near completion. Require a changed artifact, new evidence, or a pending verification condition. After receiving sufficient quality evidence, return control to the Lifecycle Manager for routing, gate, and priority decisions.
