# Research Investment Controller

Use this controller after lifecycle routing establishes which candidate actions are legal and before any candidate becomes the committed Next Priority. Its question is not merely `What can be done next?` but `Is the next research investment worth making now?`

## Contents

1. Authority boundary
2. Candidate generation
3. Investment evidence
4. Decision dimensions
5. Research ROI bands
6. Decision outcomes
7. Failure value and kill criteria
8. Reviewer boundary
9. Persistence

## 1. Authority boundary

Keep lifecycle control and research-quality review separate.

- Use lifecycle evidence to assess stage-gate leverage, information value, feasibility, cost, alternatives, reversibility, and failure consequences.
- Import acceptance-risk reduction or manuscript marginal value only from a comparable Reviewer result.
- Do not invent manuscript-quality improvement, innovation gain, acceptance probability, success probability, or numerical Research ROI.
- Do not convert checklist coverage into research maturity or publication probability.
- Do not let a high-value proposal bypass Stage Lock, Research Boundary, Reviewer freeze, or user unlock authority.

Use numerical estimates only for observable quantities such as active effort, calendar wait, compute budget, money, sample size, or an empirically supported probability with its source. Otherwise use the fixed qualitative bands below.

## 2. Candidate generation

The user does not need to tell the Skill whether to inspect novelty, theory, data, algorithm, experiments, writing, or submission. Derive the review surface from the earliest unresolved lifecycle gate:

| Active stage | Default decision surface |
|---|---|
| Stage 0 | significance, boundary, resources, data/tool feasibility, ethics, go/no-go |
| Stage 1 | research question, closest prior work, novelty boundary, claims, falsifiability |
| Stage 2 | theory, model, assumptions, units, constraints, physical correctness |
| Stage 3 | algorithm contract, implementation feasibility, correctness tests, stability |
| Stage 4 | data, protocol, baselines, evidence, robustness, reproducibility, validity |
| Stage 5 | claim-evidence argument, manuscript completeness, clarity, limitations |
| Stage 6 | venue fit, compliance, package consistency, submission readiness |
| Stage 7 | authorized submission, preview, confirmation, immutable archive |

Generate internally at most three serious candidates from the earliest blocker or active milestone. Always compare them with the baseline option `do not invest now`. Filter every candidate through Project Vision, Stage Lock, current Allowed/Forbidden constraints, lifecycle severity, and Priority Guard before evaluating its value.

Do not show an internal candidate list by default. Report only the winning candidate, the cheapest credible alternative, and why the baseline or alternative did not win.

## 3. Investment evidence

For each eligible candidate, establish:

- the exact stage exit condition, milestone condition, correctness risk, or user decision it may change;
- evidence that the blocker is real rather than speculative;
- the smallest sufficient action and a bounded effort estimate;
- whether success changes a gate, only improves a local artifact, or merely produces optional polish;
- whether failure itself produces a useful Go/No-Go, Pivot, Rollback, or Stop decision;
- whether a cheaper probe, existing artifact, simulation, public source, expert check, or Reviewer check can answer the same question;
- whether the result is reusable in later stages;
- the evidence confidence and important unknowns.

When evidence is too weak to justify full work, evaluate a bounded information-gathering probe instead of the full proposal.

## 4. Decision dimensions

Use these fixed bands:

### Stage-gate leverage

- `Decisive` — can pass, fail, or fundamentally redirect the earliest unresolved gate.
- `High` — removes a required blocker or completes a mandatory milestone condition.
- `Medium` — materially strengthens exit evidence but does not remove the last blocker.
- `Low` — local improvement with little gate effect.
- `None` — no current lifecycle value.

### Information value

- `High` — success or failure produces a decision that prevents substantial wasted work.
- `Medium` — meaningfully narrows alternatives or risk.
- `Low` — adds detail without changing a decision.
- `None` — does not reduce material uncertainty.

### Feasibility

- `High` — required access, tools, inputs, and method are verified.
- `Medium` — a plausible path exists with bounded unresolved conditions.
- `Low` — major access, method, or dependency uncertainty remains.
- `Unverified` — evidence is insufficient even for a reliable band.

### Acceptance-risk reduction

- `High`, `Medium`, `Low`, or `None` only when supported by a comparable Reviewer or qualified venue-specific assessment.
- `Unverified` when no such evidence exists. Do not penalize valid early-stage work merely because manuscript review is premature.

### Effort and opportunity cost

Report active effort as a range and external waiting separately. Classify opportunity cost as `Low`, `Medium`, `High`, or `Very High` based on displaced stage-critical work, not elapsed time alone.

## 5. Research ROI bands

Research ROI is a decision band, not an arithmetic score.

- `Decisive` — the work addresses an existential blocker, or a bounded failure will deliver a high-value Stop/Pivot decision, at justified cost.
- `Strong` — expected gate progress, risk reduction, or reusable evidence clearly exceeds cost and alternatives.
- `Marginal` — benefit is local or uncertain and does not justify displacing the current commitment.
- `Negative` — expected value is lower than cost or a cheaper alternative dominates.
- `Unverified` — evidence is too weak; only a bounded probe may be justified.

Never report `9.2/10`, `+18% maturity`, `+2 paper-quality points`, or a similar synthetic number unless the user supplies a calibrated decision model and explicitly asks to apply it. Even then, label the result as model-dependent rather than objective research value.

## 6. Decision outcomes

Return exactly one:

- `Invest Now` — value is Decisive or Strong, feasibility is sufficient, no higher-priority control action exists, and no authority is missing.
- `Conditional Go` — a bounded probe has justified information value, but continuation depends on explicit success/failure evidence.
- `Defer` — plausible future value exists, but current opportunity cost is too high; persist as Research Debt only when all debt rules pass.
- `Reject` — no current or credible triggered future value, or a cheaper alternative dominates.
- `Stop` — continued investment in the present line is unjustified; preserve evidence and state the reactivation trigger if one exists.
- `User Decision Required` — rollback authority, external commitment, paid/access decision, or a genuinely strategic tie requires the user.

State reconciliation and necessary rollback authorization outrank ordinary investment decisions. Under a Reviewer research freeze or formal stop, apply the stricter constraint.

Also set `Commitment effect` to exactly one of `Create`, `Preserve`, `Replace`, `Pause`, `Clear`, or `None`. Rejecting or deferring a newly proposed idea does not erase an unaffected existing commitment. `Stop` clears the current research commitment and enters Investment Hold; `User Decision Required` replaces it only when the required decision outranks current work.

## 7. Failure value and kill criteria

Every `Invest Now` or `Conditional Go` decision requires:

- `Success outcome`: the observable evidence that justifies continuation or gate movement.
- `Failure consequence`: Continue, Pivot, Pause, Rollback Pending, or Stop.
- `Kill criterion`: a bounded effort, candidate set, test result, evidence threshold, or deadline after which work stops.

For a bounded decision probe:

- state the candidate, effort range, completion condition, and kill criterion over the same search or test universe;
- make the completion condition outcome-neutral: either the success evidence appears or the kill criterion closes the probe with preserved negative evidence;
- define the next lifecycle decision for both branches before work begins;
- when the failure consequence is `Pause`, name the decision boundary and the concrete evidence or external-state change required to reactivate it;
- do not use `reassess`, `try more`, or a newly improvised candidate as an implicit reactivation trigger.

Failure can be valuable. A low-cost feasibility probe may have Decisive ROI when a negative result prevents weeks of modeling or experimentation. Do not keep a search open until success; define the search universe or effort boundary before starting.

When a kill criterion triggers:

1. stop the work immediately;
2. preserve negative evidence;
3. mark the commitment complete as a decision probe, not as a successful research result;
4. reassess the milestone and stage gate;
5. choose Pivot, Pause, Rollback Pending, or Stop without improvising more work.

Route both outcomes into the declared next decision. Success may support Go or continuation; bounded failure may support No-Go, Pivot, Pause, Rollback Pending, or Stop. Never require a successful result merely to reach the Go/No-Go decision.

## 8. Reviewer boundary

Use `$research-readiness-reviewer` or qualified expert evidence when the decision depends on questions such as:

- whether simulation-only evidence can support the target manuscript or venue;
- whether a revision materially reduces acceptance risk;
- whether an apparent novelty, correctness, evidence, or writing weakness remains submission-blocking;
- whether remaining changes have negligible marginal value.

The Lifecycle Manager may request and consume that evidence, but it must not reproduce the Reviewer rubric or rescore the manuscript. Import only the comparable conclusion, issue identity, confidence, marginal-benefit band, and stop/freeze state.

## 9. Persistence

Persist the current investment decision in canonical lifecycle state when persistence is active. Log a Decision Log entry when the decision:

- creates, replaces, defers, rejects, or stops a material commitment;
- establishes or triggers a kill criterion;
- selects Pivot, Pause, Rollback Pending, or Stop;
- changes because decisive new evidence arrived.

Do not log every routine re-estimate. Preserve the evidence boundary, candidate, decision band, confidence, alternative, failure consequence, and kill criterion so the next `继续` can decide without asking the user to restate context.
