# Lifecycle Control Protocol

Use this protocol to control movement inside and across the fixed research stages.

## Contents

1. Project Vision
2. Milestone Controller
3. Iteration Controller
4. Issue Severity Classifier
5. Routing Matrix
6. Priority Guard
7. Research Debt Manager
8. Investment Handoff

## 1. Project Vision

Maintain four concise fields:

- `North Star`: the durable real-world or scientific outcome the project ultimately seeks to establish.
- `Current Research Goal`: the precise result this lifecycle must deliver.
- `Contribution`: the distinctive knowledge, method, or evidence the project intends to contribute.
- `Research Boundary`: the population, system, assumptions, claims, and non-goals outside which the project will not expand.

Own and lock the fields as follows:

- Define North Star and the broad boundary in Stage 0.
- Define Current Research Goal, Contribution, and the precise boundary in Stage 1.
- Permit clarification after lock only when meaning does not change.
- Treat a semantic vision change after lock as a rollback to the earliest owning stage.

Filter every proposed action against the vision. Reject an action that does not serve the Current Research Goal or that expands the Research Boundary without unlock authority.

Keep all four fields in persistent state and use them in every decision. Show North Star in Full Audit, when it changes, or when it is needed to explain a strategic decision; do not repeat it in every compact Autopilot response.

## 2. Milestone Controller

Create two to five ordered milestones when entering a stage. Derive them from that stage's Required Deliverables; do not create generic calendar milestones.

For every milestone, define:

- ID in the form `M<stage>.<sequence>`;
- outcome;
- covered required deliverables;
- observable completion conditions;
- dependencies;
- status: `Not Started`, `Active`, `Paused`, `Complete`, or `Invalidated`;
- evidence.

Permit exactly one `Active` milestone during Normal Progress or Internal Iteration while an incomplete milestone remains. After all milestones complete, permit zero Active milestones while final exit evidence or Reviewer confirmation is pending. During Investment Hold or External Rollback Pending, pause an Active milestone if one exists and permit zero Active milestones. After lifecycle closure, permit no Active or Paused milestone. Mark a milestone complete only when every completion condition has evidence. Milestone completion does not imply stage exit.

When a new current-stage S1 or S2 issue appears, revise the active milestone or insert the smallest necessary milestone. Do not create a milestone for S0 work unless it blocks readability or submission compliance. For S3, route first: if it remains Internal Iteration, invalidate or rebuild the affected current-stage milestone; if it becomes External Rollback Pending, pause any Active milestone until authority is resolved.

Do not let a milestone:

- cross a stage boundary;
- weaken an exit condition;
- reopen a locked semantic contract;
- contain unrelated optional work;
- remain active after its completion conditions are met.

## 3. Iteration Controller

Distinguish these modes:

### Internal Iteration

Stay in the current stage when the remedy:

- changes only active-stage deliverables; or
- corrects a locked artifact while preserving its semantic contract.

Use this cycle:

`Issue or review → classify → select one fix → implement → verify → update milestone → reassess exit`

Examples:

- Add a required baseline during Stage 4 without changing the locked model or algorithm: internal iteration in Stage 4.
- Repair an experiment runner bug that still implements the locked algorithm contract: internal iteration in Stage 4.
- Correct grammar or formatting during Stage 5 or 6: internal iteration.

### External Rollback

Require rollback when a verified current correctness or exit blocker has no valid remedy that preserves the locked deliverables. Identify the earliest affected locked stage, not the stage where the symptom was discovered. Do not request rollback for a merely optional improvement.

Examples:

- Discover in Stage 4 that the objective or physical constraint in the locked model is wrong: rollback candidate to Stage 2.
- Discover that the algorithm contract cannot solve the locked model: rollback candidate to Stage 3, or Stage 2 if the model must also change.
- Prove that the locked research question itself is invalid during Stage 4: rollback candidate to Stage 1.

Reject a merely new Stage 1 idea during Stage 4 for the current lifecycle. Defer it only to a named future project when it has a concrete trigger and passes every debt rule.

Set mode to `External Rollback Pending` until the user explicitly authorizes the earliest affected stage. Stop downstream work while pending.

Pause the active milestone while rollback is pending when one exists. If all milestones were already complete, leave no milestone Active or Paused and record that the rollback arose during exit verification. If evidence later disproves the blocker, log the routing reversal and reactivate the same milestone when applicable. If the user authorizes rollback, invalidate downstream milestones and create new milestones in the unlocked stage.

### Conforming correction

Do not call a change rollback when it preserves the locked meaning. Permit localized documentation, formatting, implementation, execution, or transcription correction. If the correction changes an equation, constraint, claim, data protocol, or algorithm behavior, prove semantic equivalence; otherwise treat it as a rollback candidate.

## 4. Issue Severity Classifier

Classify lifecycle impact, not repair effort or Reviewer preference.

### S0 Cosmetic

Confine impact to grammar, formatting, naming, visual polish, or presentation. Preserve logic, claims, evidence, and every contract.

Default route: internal correction when relevant to the current milestone; otherwise reject or defer only if a future compliance trigger exists. Never rollback.

### S1 Local

Confine impact to one local detail, isolated implementation bug, missing explanation, parameter transcription, or bounded evidence item. Preserve the architecture and locked contracts.

Default route: internal iteration or conforming correction. Do not rollback unless investigation proves semantic change.

### S2 Structural

Affect a major component, milestone, comparison set, experimental design element, manuscript structure, or algorithm module, while leaving the central research premise potentially intact.

Default route: internal iteration when the earliest affected stage is current. Route to rollback pending when the valid remedy changes an earlier locked contract.

Typical Stage 4 examples include a missing required baseline, ablation, robustness test, or invalid comparison design.

### S3 Fundamental

Invalidate or materially redefine the central research question, novelty boundary, theoretical model, physical correctness, algorithm contract, experimental evidence basis, or principal conclusion.

Default route:

- internal rework when the earliest affected stage is the active stage and no locked contract changes;
- external rollback pending when the earliest affected stage is locked.

Never defer an unresolved S3 issue as Research Debt.

## 5. Routing Matrix

Determine route using all three variables: severity, earliest affected stage, and contract effect.

| Condition | Route |
|---|---|
| Remedy stays inside the active stage | Internal Iteration |
| Remedy touches a locked artifact but proves semantic equivalence | Internal Iteration as conforming correction |
| Verified current blocker requires semantic change to an earlier locked stage | External Rollback Pending |
| Optional proposal targets a locked stage and does not help current exit | Rejected for this lifecycle, or Research Debt for a named future project if fully eligible |
| Proposal does not help current exit but meets every debt rule | Research Debt |
| Proposal does not help current exit and fails debt rules | Rejected |

Severity alone never authorizes rollback. `S3` raises urgency; the earliest affected locked contract determines rollback.

## 6. Priority Guard

Route every new idea, request, Reviewer comment, and optional improvement through these gates in order:

1. **Vision:** Does it serve the Current Research Goal and stay inside the Research Boundary?
2. **Target:** What is the earliest stage it affects?
3. **Validity:** Is it a real correctness or exit-gate issue, and what is its severity?
4. **Contract:** Can it be completed without changing a locked semantic contract?
5. **Current Exit:** Does it directly remove a current blocker or complete the active milestone?
6. **Displacement:** Does it affect an earlier dependency Stage, or within the same affected Stage have greater severity than the existing Next Priority?
7. **Debt:** If it does not help current exit, does it satisfy every Research Debt rule?

Return exactly one disposition:

- `Accepted`: lifecycle-eligible current-stage work; send it to the Research Investment Controller rather than activating it immediately.
- `Deferred`: future value with a concrete trigger; use `Deferred as RD-NNN` only after the debt record is persisted, otherwise state `Deferred — not persisted`.
- `Rejected`: no current exit value, outside vision/boundary, redundant, or cost exceeds benefit.
- `Rollback Pending`: a verified current blocker requires semantic change to a locked stage; await explicit user authorization.

Never respond to a new idea with unqualified encouragement. State its lifecycle disposition and preserve the current commitment unless the guard and Research Investment Controller both justify displacement.

After the guard identifies an Accepted candidate, evaluate it against the `do not invest now` baseline and the cheapest credible alternative. Only `Invest Now` or `Conditional Go` may become the Next Priority. The Execution Planner may decompose it only in Execute mode or on an explicit action-plan request. Execution tasks may not influence stage, route, investment, debt, or rollback decisions.

Order competing current issues lexicographically: earliest affected Stage first, then severity `S3 → S2 → S1 → S0`, then direct stage-exit benefit, then lower Cost. State reconciliation and a necessary rollback authorization outrank ordinary issue work.

## 7. Research Debt Manager

Use Research Debt as a controlled deferred-decision register, not an unlimited idea backlog.

Defer a proposal only when all are true:

- it is not required for current correctness or stage exit;
- leaving it undone does not weaken a current central claim;
- it plausibly benefits a named later stage, revision cycle, or future project;
- it does not require an unauthorized change to a locked stage in the current lifecycle; an idea that would do so may target only a named future project;
- it has a concrete activation trigger;
- its future value is at least plausible relative to its cost.

Reject `以后有空再做` as an activation trigger.

After persistence succeeds, record:

- stable ID `RD-NNN`;
- proposal and origin;
- vision alignment;
- target stage or future project;
- activation trigger;
- qualitative Cost and Benefit;
- expiry or retirement condition;
- status: `Deferred`, `Activated`, or `Retired`;
- disposition evidence.

Apply these controls:

- Never let Deferred debt block stage exit or appear as Next Priority.
- Never invent or reserve an `RD-NNN` ID in read-only mode. Return the full deferred candidate without an ID and state that it was not persisted.
- Activate at most one debt item, only when its trigger occurs and it passes the Priority Guard again.
- Reassess debt only at stage entry, after a priority completes, after material new evidence, or on explicit user request.
- Retire debt when its target stage locks, its premise disappears, its benefit falls below cost, or the current lifecycle ends.
- Move an idea to a named future project rather than carrying it indefinitely across locked stages.

## 8. Investment Handoff

Use qualitative bands only before handing an Accepted candidate to the Research Investment Controller:

- `Cost`: Low / Medium / High / Very High
- `Stage-exit benefit`: None / Low / Medium / High / Decisive

Reject current execution when expected stage-exit benefit is lower than cost. Debt eligibility still requires a concrete future trigger; low current benefit does not automatically create debt. Evaluate gate leverage, information value, feasibility, effort, alternatives, failure consequence, and kill criterion using [research-investment-controller.md](research-investment-controller.md). Do not calculate a numerical ROI.

Use these lifecycle dispositions as inputs, not final investment decisions. In Full Audit, report them with their evidence when material:

- `Accepted for investment evaluation — <reason>.`
- `Deferred as RD-NNN — Trigger: <condition>; Reason: <sentence>.`
- `Deferred — not persisted — Trigger: <condition>; Reason: <sentence>.`
- `Rejected — Cost: <band>; Stage-exit benefit: <band>; Reason: <sentence>.`
- `Rollback Pending — Earliest affected stage: Stage N; user unlock required; Reason: <sentence>.`

The final current-investment decision must be exactly one of `Invest Now`, `Conditional Go`, `Defer`, `Reject`, `Stop`, or `User Decision Required`.
