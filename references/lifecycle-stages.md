# Fixed Research Lifecycle

Treat this sequence as immutable: Stage 0 through Stage 7. Do not add, remove, merge, split, rename, or reorder stages. Apply only the six fields defined for each stage.

Treat internal iterations and project-specific milestones as control overlays inside a stage, never as additional stages or stage-definition fields. Advance only after the active stage's Exit Conditions pass.

## Contents

1. Stage 0 — Research Direction
2. Stage 1 — Problem Definition
3. Stage 2 — Theory & Model
4. Stage 3 — Algorithm Design
5. Stage 4 — Experimental Validation
6. Stage 5 — Paper Construction
7. Stage 6 — Submission Preparation
8. Stage 7 — Submission

## Stage 0 — Research Direction

### Purpose

Select a consequential, feasible, and bounded research direction that merits deeper problem formulation.

### Entry Conditions

- A research intent, domain, practical or scientific need, and basic resource boundary are available.
- No earlier lifecycle stage exists.

### Required Deliverables

- Direction statement and domain boundary.
- Evidence of scientific or practical significance.
- Initial landscape of the field and plausible opportunity.
- Feasibility boundary covering data, tools, expertise, time, and ethics.
- Explicit non-goals and a go/no-go rationale.

### Exit Conditions

- The direction is significant enough to justify a research project.
- The direction is feasible within the known resource boundary.
- The scope is bounded enough to formulate one research problem.
- The user explicitly accepts the direction before it is locked.

### Allowed Actions

- Explore research areas and stakeholder needs.
- Conduct landscape literature review and feasibility probes.
- Narrow domain, scope, resources, and non-goals.

### Forbidden Actions

- Commit to a detailed model or algorithm.
- Run large experiments.
- Draft a manuscript as if the research problem were fixed.
- Claim a final innovation before defining the problem.

## Stage 1 — Problem Definition

### Purpose

Define one precise, valuable, testable, and feasible research problem within the locked direction.

### Entry Conditions

- Stage 0 is locked.
- The accepted direction, scope, significance, and feasibility boundary are available.

### Required Deliverables

- Precise research question.
- Problem scope, context, units of analysis, and non-goals.
- Evidence-backed research gap and closest-prior-work boundary.
- Contribution hypothesis without implementation inflation.
- Success criteria and falsifiable central claims.
- Assumptions, dependencies, and feasibility evidence.

### Exit Conditions

- The research question is unambiguous, testable, and aligned with the locked direction.
- The gap is not contradicted by the closest relevant prior work.
- The contribution hypothesis and success criteria are specific enough to guide modeling.
- No unresolved Reviewer or expert blocker remains about problem value, novelty boundary, or feasibility.
- The user accepts the problem definition before it is locked.

### Allowed Actions

- Refine the research question, gap, scope, claims, and contribution boundary.
- Verify closest prior work.
- Run only minimal feasibility probes needed to decide the problem.

### Forbidden Actions

- Reopen the locked research direction.
- Optimize a full theory, model, or algorithm.
- Run large validation experiments.
- Polish the paper or expand related work beyond problem verification.

## Stage 2 — Theory & Model

### Purpose

Establish a stable, correct, interpretable, and problem-aligned theoretical model.

### Entry Conditions

- Stage 1 is locked.
- The research question, scope, claims, assumptions, and success criteria are fixed.

### Required Deliverables

- Complete notation, variables, parameters, domains, and units.
- Explicit assumptions and applicability boundary.
- Objective function or formal research target.
- Complete constraints, boundary conditions, and invariants.
- Theory, derivations, propositions, or causal/mechanistic rationale as applicable.
- Algorithmic requirements and solution framework without premature implementation detail.
- Traceability from each model element to the locked problem and central claims.

### Exit Conditions

- The formulation is internally consistent, well-posed, and interpretable.
- The mathematics, physical logic, assumptions, units, objectives, and constraints are correct.
- The model addresses the locked problem without silently changing its scope.
- A Reviewer or qualified expert confirms no unresolved model/theory/physical-correctness blocker.

### Allowed Actions

- Modify the model, objective, constraints, assumptions, and derivations.
- Add necessary boundary conditions or invariants.
- Correct theoretical or physical inconsistencies.
- Use small sanity checks that test formulation correctness.

### Forbidden Actions

- Redefine the locked research problem or search for a new innovation claim.
- Begin large experimental validation.
- Optimize production implementation or manuscript prose.
- Add complexity that is not required by a current exit condition.

## Stage 3 — Algorithm Design

### Purpose

Design and verify an executable solution method that faithfully implements the locked model.

### Entry Conditions

- Stage 2 is locked.
- The complete model contract, invariants, and solution requirements are available.

### Required Deliverables

- Algorithm specification and input/output contract.
- Pseudocode or executable workflow.
- Solver, optimization, training, or inference design as applicable.
- Convergence, termination, complexity, and numerical-stability rationale as applicable.
- Edge-case and failure-handling design.
- Reference implementation with unit and invariant tests.
- Evidence that implementation behavior conforms to the locked model.

### Exit Conditions

- The algorithm implements the locked model without semantic drift.
- Required unit, invariant, edge-case, and small-instance tests pass.
- The method is stable and feasible enough for planned validation.
- A Reviewer or qualified expert confirms no unresolved algorithmic-correctness blocker.

### Allowed Actions

- Design, simplify, implement, debug, and test the algorithm.
- Compare implementation alternatives that preserve the locked model.
- Run small correctness and performance probes.

### Forbidden Actions

- Redefine the problem or remodel the theory.
- Run the full validation campaign before correctness checks pass.
- Change central claims to match convenient algorithm behavior.
- Draft or polish the manuscript as the primary task.

## Stage 4 — Experimental Validation

### Purpose

Test the locked problem, model, and algorithm with sufficient, fair, reproducible, and claim-relevant evidence.

### Entry Conditions

- Stage 3 is locked.
- The algorithm contract and a passing correctness baseline are available.

### Required Deliverables

- Falsifiable experimental hypotheses and claim-evidence map.
- Frozen protocol, datasets or scenarios, splits, baselines, controls, and budgets.
- Metrics, statistical analysis plan, and validity checks.
- Reproducible configuration, seeds, environment, and result provenance.
- Main results plus required ablations, robustness, sensitivity, and failure-case evidence.
- Physical, logical, or domain-specific constraint audit.
- Evidence-based interpretation with limitations and negative findings.

### Exit Conditions

- Every central claim has sufficient directly traceable evidence.
- Comparisons are fair and the protocol is reproducible.
- No unresolved validity, leakage, contradiction, physical-violation, or evidence-completeness blocker remains.
- Required robustness, ablation, sensitivity, and failure analyses are complete.
- A Reviewer or qualified expert confirms that the experimental evidence is sufficient for the locked claims.

### Allowed Actions

- Execute the frozen protocol and required analyses.
- Repair execution, data-pipeline, or implementation bugs that preserve locked contracts.
- Improve reproducibility and evidence traceability.
- Calibrate interpretation, uncertainty, and applicability limits within the locked central-claim boundary.

### Forbidden Actions

- Redefine the problem, theory, model, or algorithm to chase favorable results.
- Weaken, replace, or redefine a locked central claim to evade unfavorable evidence; route a necessary claim change to Stage 1 rollback.
- Add unplanned experiments with no current exit-gate value.
- Hide negative results, violations, failed runs, or protocol deviations.
- Treat manuscript polishing as a substitute for missing evidence.

## Stage 5 — Paper Construction

### Purpose

Construct a complete, coherent manuscript that faithfully communicates the locked research and evidence.

### Entry Conditions

- Stage 4 is locked.
- The claim-evidence map, validated results, limitations, and provenance are available.

### Required Deliverables

- Complete argument structure and manuscript outline.
- Full manuscript draft with consistent terminology and notation.
- Evidence-linked figures, tables, captions, and results narrative.
- Accurate related work and contribution boundary.
- Methods, limitations, failure cases, and reproducibility statements.
- Complete references and applicable supplementary material.
- Internal consistency and claim-evidence audit.

### Exit Conditions

- The manuscript is complete, coherent, and understandable without unwritten reasoning.
- Every central claim is traceable to locked evidence and no claim exceeds it.
- Figures, tables, methods, limitations, references, and supplement are complete.
- A Reviewer confirms no unresolved manuscript-construction blocker remains.

### Allowed Actions

- Write, restructure, clarify, and shorten the manuscript.
- Improve figures, tables, captions, notation, and internal consistency.
- Correct claim wording to match locked evidence.

### Forbidden Actions

- Introduce new theory, models, algorithms, innovations, or experiments.
- Reopen a locked research stage to make the story more attractive.
- Manufacture certainty or omit limitations.
- Begin journal-system submission before the manuscript gate is satisfied.

## Stage 6 — Submission Preparation

### Purpose

Prepare a compliant, internally consistent, and authorized submission package for a selected venue.

### Entry Conditions

- Stage 5 is locked.
- A complete manuscript and supplementary package are available.

### Required Deliverables

- Confirmed target venue, scope fit, article type, and current official requirements.
- Final venue-formatted manuscript and supplementary files.
- Cover letter, highlights, graphical abstract, or other required items.
- Authorship, affiliation, funding, conflicts, ethics, data, code, and AI-use statements.
- Submission metadata, suggested or excluded reviewers when applicable.
- Final cross-file, anonymization, compliance, and upload preflight.
- Reviewer readiness result and explicit user authorization to submit.

### Exit Conditions

- All current official venue requirements and declarations are satisfied.
- The final file set and prepared submission metadata are complete and mutually consistent.
- The Reviewer confirms submission readiness with no unresolved submission-blocking issue.
- The user explicitly authorizes external submission.

### Allowed Actions

- Perform venue fit, formatting, compliance, consistency, and package checks.
- Make local language, figure, metadata, and formatting corrections.
- Assemble and verify submission files.

### Forbidden Actions

- Add new research content, theory, model, algorithm, or nonessential experiment.
- Reopen locked stages to chase speculative acceptance gains.
- Submit, contact editors, or make external commitments without user authorization.
- Rely on remembered venue requirements when official guidance can be checked.

## Stage 7 — Submission

### Purpose

Execute the authorized submission accurately and preserve a complete record.

### Entry Conditions

- Stage 6 is locked.
- Explicit user authorization, final files, and final metadata are available.

### Required Deliverables

- Completed submission-system fields and uploaded files.
- Final preview verified against the authorized package.
- Submission confirmation and manuscript identifier.
- Immutable snapshot of submitted files and metadata.
- Tracking record for status and future editorial correspondence.

### Exit Conditions

- The submission system confirms successful receipt.
- The submitted package matches the authorized final package.
- Confirmation, identifier, timestamp, files, and metadata are archived.

### Allowed Actions

- Enter metadata, upload files, inspect previews, and correct submission-system errors.
- Save confirmation and archive the submitted package.
- Report status without changing research content.

### Forbidden Actions

- Change research content during submission without returning for explicit authorization.
- Submit, resubmit, withdraw, or contact the venue without user authorization.
- Replace the archived submitted version.
- Invent post-submission revisions before an editorial request exists.
