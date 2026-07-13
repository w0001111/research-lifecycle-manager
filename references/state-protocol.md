# Lifecycle State, Debt, and Decision Protocol

Use project-local state to preserve vision, lifecycle readiness, milestones, locks, iterations, the current research-investment decision, commitment, optional Execution Plan, debt, and decision provenance across conversations and agents. Do not claim that conversation memory alone preserves lifecycle authority.

## Contents

1. Persistence activation
2. State root
3. Canonical lifecycle state
4. State recovery and reconciliation
5. Lifecycle issue continuity
6. Decision Log
7. Research Debt register
8. Project initialization
9. Internal iteration
10. Forward transition and downstream revalidation
11. Unlock and rollback
12. Persistence integrity

## 1. Persistence activation

Persist state when either condition applies:

- the user asks to manage, continue, track, save, lock, unlock, resume, explain, or hand off the project;
- an associated `.research-lifecycle/lifecycle-state.md` already exists.

Keep a one-time stage assessment read-only when neither condition applies. In read-only mode, do not assign durable transition, decision, lifecycle-issue, or Research Debt IDs and do not claim that a lock can be recovered by another agent.

## 2. State root

Resolve the project root in this order:

1. Use the project path explicitly supplied by the user.
2. Reuse the project containing the associated lifecycle state.
3. Use the narrowest writable project root containing the primary research artifacts.
4. If no associated writable root is available, do not save elsewhere. Report the state as not persisted.

Store only:

```text
<project>/.research-lifecycle/
├── lifecycle-state.md
├── decision-log.md
├── research-debt.md
└── transitions/
    ├── T001.md
    ├── T002.md
    └── ...
```

Do not store manuscript text, raw data, credentials, or sensitive results in lifecycle control files.

## 3. Canonical lifecycle state

Keep these fields in `lifecycle-state.md`:

```text
# Research Lifecycle State

State schema: 3.0
Project:
Project ID:
Project root:
Artifact and evidence boundary:
Operating intent: Autopilot Decision | Execute | Full Audit
Current stage:
Assessment status: Verified | Provisional
Control mode: Normal Progress | Internal Iteration | Investment Hold | External Rollback Pending | State Reconciliation | Transition | Closed
Iteration count in current stage:
Current milestone:
Current objective:
Next priority:
Next-priority completion condition:
Last transition:
Last decision:
Last updated:

## Project Vision
North Star:
Current Research Goal:
Contribution:
Research Boundary:

## Stage Status
| Stage | Name | Status | Exit evidence | Lock transition | Lock decision |

## Current Milestones
| ID | Outcome | Covered deliverables | Completion conditions | Dependencies | Status | Evidence |

## Current Deliverable Checks
| Check | Status: complete/incomplete/unverified | Evidence |

## Current Exit Gate
| Condition | Status: met/unmet/unverified | Evidence |

## Lifecycle Readiness
Confidence: High | Medium | Low
Confidence reason:
Critical blocker:
Submission critical path:
| Dimension | Status: Locked/Provisional/Blocked/Not reached/Invalidated/Closed | Evidence |

## Current Investment Decision
Candidate:
Decision: Invest Now | Conditional Go | Defer | Reject | Stop | User Decision Required
Commitment effect: Create | Preserve | Replace | Pause | Clear | None
Research ROI: Decisive | Strong | Marginal | Negative | Unverified
Decision confidence: High | Medium | Low
Stage-gate leverage: Decisive | High | Medium | Low | None
Information value: High | Medium | Low | None
Acceptance-risk reduction: High | Medium | Low | None | Unverified
Feasibility: High | Medium | Low | Unverified
Estimated active effort:
External waiting:
Opportunity cost: Low | Medium | High | Very High
Cheapest alternative:
Success outcome:
Failure consequence: Continue | Pivot | Pause | Rollback Pending | Stop
Kill criterion:
Decision evidence boundary:
Decision evidence:
Next decision trigger:

## Current Execution Plan
Status: None | Active | Complete | Invalidated
Generated:
Scope: Full Next Priority | Today's slice
Objective:
Total active effort:
External waiting:
Common pitfalls:
Stop condition:
| Task | Subtasks | Deliverable | Acceptance criteria | Estimated active effort | Status | Evidence |

## Lifecycle Issues
| Issue ID | Source ID | Severity | Earliest affected stage | Contract effect | Route | Status | Evidence |

## Active Constraints
### Allowed
### Forbidden

## Unlock Authority
None, or the exact user instruction plus affected stages.
```

Use only these stage statuses:

- `Not Started`
- `Active`
- `Locked`
- `Invalidated by Unlock`
- `Closed` for Stage 7 only

Apply these invariants:

- In every valid open lifecycle state, permit exactly one `Active` stage. During State Reconciliation, treat conflicting observed counts as invalid evidence to repair, not as authorized work states.
- After Stage 7 is `Closed`, permit zero `Active` stages and require all prior stages to be `Locked`.
- Require all stages before the Active stage to be `Locked`. During imported-history reconstruction, choose the earliest unverified stage as Active before treating the state as valid.
- Require later stages to be `Not Started` in a normal forward lifecycle or `Invalidated by Unlock` after rollback.
- During Normal Progress or Internal Iteration, permit exactly one Active milestone while incomplete milestones remain; after all milestones complete, permit zero while exit verification is the current investment candidate or commitment.
- During Investment Hold, permit zero Active milestones and at most one Paused milestone; require no executable commitment and require a reactivation trigger or an explicit terminal Stop decision.
- During External Rollback Pending, permit zero Active milestones and at most one Paused milestone; permit none when the blocker arose after all milestones completed.
- During State Reconciliation, do not advance work; preserve observed milestone statuses until repaired.
- After closure, permit zero Active or Paused milestones.
- After closure, require `Next priority: None` and `Next-priority completion condition: Not applicable`.
- During every open lifecycle, require exactly one Current Investment Decision with an evidence boundary, confidence, alternative, failure consequence, and next decision trigger.
- For `Invest Now` or `Conditional Go` with commitment effect Create or Replace, require exactly one Next Priority with one completion condition and kill criterion. For a bounded decision probe, require the candidate, effort, completion condition, and kill criterion to describe the same bounded universe; require the completion condition to close on either success evidence or kill-triggered negative evidence; and require a declared next decision for both branches. A `Pause` failure branch must name a concrete reactivation trigger rather than `reassess` alone. For Defer or Reject with effect Preserve, keep the unaffected existing commitment. For Defer, Reject, or Stop with effect Pause, Clear, or None, require `Next priority: None`, `Next-priority completion condition: Not applicable`, and a concrete Next decision trigger or `None — stopped without trigger`. For `User Decision Required`, State Reconciliation, or Transition, require exactly one control commitment with an authority or completion boundary.
- Permit an Active Execution Plan only in Execute mode, on an explicit action-plan request, or for authorized reconciliation/transition work. Map it only to the committed Next Priority, completion condition, and kill criterion. Use only `Not Started`, `In Progress`, `Blocked`, `Complete`, or `Invalidated` as execution-task status.
- Require every Execution Plan to comply with Allowed and Forbidden constraints. Under External Rollback Pending, permit only decision-preparation work; under State Reconciliation, permit only state repair. In Autopilot Decision mode, permit `Status: None` without task rows. After closure, require all investment, commitment, and plan fields to be not applicable and no task rows.
- Require the readiness map to follow the stage chain: later artifacts may be Provisional but cannot be Locked before earlier stages lock.

Do not store a quality score. Recompute Completion from current deliverable checks.

## 4. State recovery and reconciliation

Before continuing an existing state:

1. Read `lifecycle-state.md`, `decision-log.md`, `research-debt.md`, and the latest referenced transition.
2. Verify State schema, Project ID, project root, and artifact/evidence boundary against the current project.
3. Verify the stage and milestone invariants above.
4. Verify that every referenced transition, decision, issue, and debt ID exists and is unique; allow `Imported — evidence reconstructed` in place of a historical transition only when the initialization decision documents the evidence.
5. Verify that the latest lock and unlock chain agrees with the Decision Log and transition archives.
6. Verify that the readiness map agrees with the stage chain, exit evidence, and later provisional artifacts.
7. Verify that the Current Investment Decision uses the permitted bands, has a valid commitment effect, evidence boundary, alternative, failure consequence, kill criterion when required, and agrees with current constraints and Reviewer stop state. For a bounded probe, also verify outcome-neutral completion, scope consistency, both successor branches, and a concrete reactivation trigger for `Pause`.
8. Verify that Next Priority is present only for a committed decision or mandatory control action and has one completion condition.
9. Verify that an Active Execution Plan maps only to that commitment, completion condition, and kill criterion; preserve completed task evidence.
10. Reconcile Reviewer source IDs without creating duplicate lifecycle issues for the same root cause.
11. Detect artifact changes made after the last recorded boundary and decide whether they are conforming, current-stage iteration, possible locked-stage drift, or evidence that invalidates the investment decision.

If all checks pass, continue from recovered state. If a conflict is material:

- set Control mode to `State Reconciliation` and Assessment status to `Provisional`;
- stop research actions and stage transitions;
- preserve all existing files;
- make the smallest evidence-backed state repair the single control commitment and invalidate any stale research Execution Plan;
- append a corrective Decision Log entry instead of rewriting history;
- return to the prior valid control mode only after invariants pass.

For an older schema belonging to the same verified Project ID, migrate by adding missing v3.0 fields, append a migration Decision Log entry, and preserve every prior transition and decision. When migrating v2.1 or v2.2:

1. preserve Project ID, vision, stage chain, milestones, checks, issues, locks, debt, and historical decisions;
2. reconstruct the readiness map from evidence without converting artifact existence into a lock;
3. treat the prior Next Priority as an investment candidate, not as automatically approved work;
4. evaluate the candidate against the current evidence and `do not invest now` baseline;
5. preserve completed execution evidence, but set an unverified or stale plan to Invalidated until the investment decision passes;
6. append the migration decision and update canonical state last.

If the older state lacks Project ID, require matching artifact paths plus explicit user confirmation before binding a new ID. For a newer unsupported schema, do not downgrade or write; report the incompatibility and make compatible tooling or user direction the control commitment.

Do not merge two plausible project states or infer a Project ID match from similar titles. Request the intended project when identity remains ambiguous.

## 5. Lifecycle issue continuity

Assign stable IDs `LI-NNN` only when persistence is active. Keep the same ID across rewording, Reviewer rounds, severity changes, recurrence, and route changes when the root cause is unchanged.

Use only these statuses:

- `Open` — issue remains and no sufficient remedy is present.
- `Resolved` — remedy exists but required verification is pending.
- `Closed` — comparable evidence verified the remedy.
- `Reopened` — later evidence reintroduced the same root cause.

Treat Open and Reopened issues as current. Do not mark an issue Closed merely because an edit was made. Keep external Reviewer IDs in `Source ID`; do not replace lifecycle identity with Reviewer identity.

Before assigning a new ID, reconcile existing issues by root cause and affected contract. In read-only mode, describe the issue without pretending the ID is durable.

## 6. Decision Log

Maintain `decision-log.md` as an append-only table:

```text
# Research Lifecycle Decision Log

State schema: 3.0
Project ID:

| ID | Date | Decision | Stage | Control mode | Reason | Evidence | Authority | Consequence | Related records |
```

Assign the next unused ID `DNNN` immediately before writing. Rescan existing IDs to avoid collision. Use ISO-8601 timestamps with timezone. Escape table delimiters and replace embedded newlines in cell values. Never edit or delete an existing row. Correct an error with a new row that supersedes the earlier ID.

Log these decisions:

- initialize or semantically change Project Vision;
- create or materially revise a milestone plan;
- classify and route an S2 or S3 issue;
- defer, activate, retire, or transfer Research Debt;
- reject or accept a proposed rollback;
- lock, unlock, revalidate, advance, invalidate, or close a stage;
- repair a state conflict;
- record `Invest Now`, `Conditional Go`, `Defer`, `Reject`, `Stop`, or `User Decision Required` when it creates or changes a material commitment;
- establish or trigger a material kill criterion, Pivot, Pause, or Stop;
- replace the Next Priority because a more valuable or fundamental decision displaced it.

Do not log routine S0 corrections, ordinary S1 fixes, or every checklist update unless they change lifecycle control.

For every stage lock, state the lock reason, exact exit evidence, Reviewer or expert evidence, locked contract, newly forbidden changes, date, and authority. Link the transition ID.

## 7. Research Debt register

Maintain `research-debt.md` as:

```text
# Research Debt

State schema: 3.0
Project ID:

| ID | Proposal | Origin | Vision alignment | Target | Activation trigger | Cost | Benefit | Expiry | Status | Evidence / disposition |
```

Assign the next unused `RD-NNN` only after the file is writable and immediately before persisting the row. Use only `Deferred`, `Activated`, or `Retired` as status. Never delete debt; retire it with a reason. Do not place rejected ideas in the debt register; record a major rejection in the Decision Log when needed.

Allow no more than one Activated item. Copy an Activated item's work into the single Next Priority only after it passes the Priority Guard and receives `Invest Now` or `Conditional Go` from the Research Investment Controller. When work completes or the premise expires, mark the item Retired and record the reason.

For defer, activate, retire, or transfer operations: reserve the needed debt and decision IDs, update the debt register, append the Decision Log entry, then update Last decision in canonical state. Report the debt operation as persisted only when all required writes succeed; otherwise report the partial record for reconciliation.

If persistence is inactive or writing fails, return `Deferred — not persisted` with proposal, target, trigger, cost, benefit, and retirement condition. Do not emit an `RD-NNN` ID.

## 8. Project initialization

1. Establish State schema and a stable opaque Project ID; never reuse an ID based only on a matching title or path.
2. Recover or establish the four Project Vision fields.
3. Record the artifact/evidence boundary.
4. Inspect lifecycle artifacts in Stage 0–7 order.
5. Record direct exit evidence for every proposed prior lock.
6. Stop at the first unmet or unverified exit condition.
7. Mark that stage Active and later stages Not Started.
8. Create two to five milestones for the active stage and activate the first incomplete one.
9. Construct the readiness map and confidence from direct evidence.
10. Generate lifecycle-eligible candidate investments, evaluate them against `do not invest now`, and persist the first investment decision; do not create an Execution Plan in Autopilot Decision mode.
11. Use Provisional when any predecessor lock or vision component lacks sufficient evidence.
12. Do not fabricate historical transitions or decisions. Mark imported locks `Imported — evidence reconstructed` and record one initialization decision describing the evidence boundary.

## 9. Internal iteration

When an issue routes to Internal Iteration:

1. Keep the active stage and all locks unchanged.
2. Assign or preserve a lifecycle issue ID when persistence is active.
3. Increment the current-stage iteration count after a new fix cycle begins, not after every small edit.
4. Revise the active milestone only when its completion condition must change.
5. Reevaluate the candidate through the Research Investment Controller before keeping or replacing a commitment.
6. Keep one Next Priority only for `Invest Now` or `Conditional Go`; otherwise stop, defer, reject, or request the required user decision.
7. Preserve completed Execution Plan evidence. In Execute mode regenerate only the remaining approved slice; invalidate the plan when the investment decision or kill criterion changes.
8. After an edit, mark the issue Resolved until comparable verification permits Closed.
9. Update milestone evidence, readiness, and the stage gate after verification.
10. Log S2/S3 routing, a material investment decision, kill-criterion trigger, or material milestone change; do not log routine S0/S1 corrections.

Do not create a transition archive for internal iteration.

## 10. Forward transition and downstream revalidation

Create the next unused immutable transition file before changing canonical state. Never overwrite or renumber a transition.

Record:

```text
# TNNN — Lifecycle Transition

Project:
Project ID:
From stage:
To stage:
Decision ID:
Decision: Locked and advanced | Revalidated and advanced | User-authorized unlock | Lifecycle closed
Reason:
Exit conditions and evidence:
Reviewer or expert evidence:
Completed or invalidated milestones:
Locked or unlocked deliverables and contracts:
Newly forbidden actions:
User authorization when applicable:
Transition timestamp:
```

For a normal forward transition:

1. Reserve the next Decision ID and Transition ID after rescanning existing records.
2. Write the transition archive.
3. Append its Decision Log entry.
4. Mark the exited stage Locked, or Stage 7 Closed.
5. Mark only the immediate next stage Active.
6. Create the new stage's milestones and activate the first.
7. Reset iteration count, current checks, gate, current issues, constraints, objective, readiness, investment decision, Next Priority, and Current Execution Plan for the new stage; rerun the investment decision from zero and do not compile a plan unless Execute mode or an explicit plan request requires it.
8. Close or transfer every remaining nonblocking issue explicitly; do not silently discard it.
9. Reassess eligible Research Debt at the stage-entry trigger without activating it automatically.
10. Link Last transition and Last decision in canonical state.

For Stage 7 closure, skip creation of a next Active stage or milestone, set the investment decision and Next Priority to not applicable, set every Execution Plan field to `Not applicable — lifecycle closed`, retire or explicitly transfer every remaining Research Debt item, and set Control mode to Closed.

After an unlock, re-enter invalidated downstream stages one at a time:

1. Permit reuse of prior deliverables, but treat their exit evidence as unverified against the changed upstream contract.
2. Mark only the immediate next invalidated stage Active.
3. Rebuild its milestones around the changed dependency.
4. Require all Exit Conditions and comparable Reviewer evidence again.
5. Record `Revalidated and advanced` when it locks again.
6. Keep all later invalidated stages closed to work until reached sequentially.

If the archive or Decision Log write fails, do not update canonical state or claim the stage is locked, unlocked, revalidated, or closed.

## 11. Unlock and rollback

Treat only an explicit user instruction as unlock authority. Never infer it from urgency, a Reviewer comment, a changed file, or a request to improve results.

When the user names Stage N:

- If Stage N equals the earliest affected stage, accept the scope.
- If Stage N is earlier, accept the wider rollback, report its additional cost, and record it.
- If Stage N is later than the earliest affected stage, do not perform an insufficient rollback. Explain the evidence and request authorization for the earliest affected stage or an earlier one.

For an authorized unlock:

1. Record the user's exact instruction.
2. Reserve transition and decision IDs.
3. Create an immutable transition with `Decision: User-authorized unlock`.
4. Append the Decision Log entry with reason, evidence, authority, and downstream consequence.
5. Mark the authorized stage Active.
6. Mark every later locked, active, or closed stage Invalidated by Unlock.
7. Invalidate or archive their active milestone state.
8. Preserve earlier archives and decisions.
9. Create new milestones and exit evidence requirements before resuming.

For an unqualified `我要重新开始`, apply the same process from Stage 0.

When rollback is necessary but not authorized, keep the stage chain unchanged, set mode External Rollback Pending, pause the current milestone when one is Active, and set the investment decision to `User Decision Required`. Make only the explicit unlock decision the Next Priority. Invalidate research Execution Plans; create decision-preparation work only in Execute mode or on explicit request, and never include the semantic remedy. If later evidence disproves the blocker, log the reversal, reactivate the paused milestone when applicable, and rerun the investment decision from zero.

## 12. Persistence integrity

Apply write order exactly as specified. Update canonical state last. If any earlier write fails, preserve the previous canonical state, report every partial artifact created, and never claim that a lock, unlock, debt disposition, decision, revalidation, or transition succeeded.

After a persistent operation, report paths only when the selected output mode allows operational detail. In the default three-block output, place persistence status concisely inside `Critical Path`; in Full Audit, include the detailed persistence record.

On recovery, treat an archive or Decision Log entry not referenced by canonical state as a possible interrupted write. Reconcile it using evidence; do not delete it or apply it automatically.
