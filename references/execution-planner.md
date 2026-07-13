# Execution Planner

Use this module only in Execute mode, on an explicit daily/action-plan request, or for authorized reconciliation/transition work after the Research Investment Controller has approved exactly one commitment. The investment decision decides whether work is worth doing; the Execution Planner compiles approved work into an executable session. It does not choose the stage, evaluate ROI, change priority, reopen a lock, or create a backlog.

## Contents

1. Authority boundary
2. Planning inputs
3. Work-session scope
4. Task and subtask design
5. Deliverables and acceptance
6. Time, pitfalls, and stopping
7. Control-mode adaptations
8. Continuation and persistence
9. Fixed output contract

## 1. Authority boundary

Plan only the single action already committed as Next Priority after both the Priority Guard and Research Investment Controller. Require `Invest Now` or `Conditional Go`, unless the work is mandatory state reconciliation, transition, or user-decision preparation. Every task and subtask must directly contribute to its completion condition, kill criterion, or an explicitly identified first daily slice.

Do not use the Execution Plan to:

- introduce another priority, optional improvement, or parallel workstream;
- activate or perform Research Debt;
- add work from a later lifecycle stage;
- implement a locked-stage semantic change without user unlock authority;
- turn all Reviewer findings into a task list;
- weaken a deliverable, milestone, or exit criterion because of time pressure.
- rescue work after its kill criterion triggers without a new investment decision.

If a proposed task fails this boundary, remove it from the plan and preserve its prior lifecycle disposition.

## 2. Planning inputs

Before planning, identify:

- current stage, Control Mode, and active or paused milestone;
- the exact Next Priority and its completion condition;
- the current investment decision, Research ROI band, success outcome, failure consequence, and kill criterion;
- Allowed and Forbidden actions;
- current exit blockers and the earliest dependency they affect;
- prior execution-task status when persistent state exists;
- available artifacts, tools, data access, permissions, and project conventions;
- the user's stated time budget, deadline, environment, and desired deliverable form.

Treat unavailable access, unknown tools, and missing data as constraints. Do not invent access, filenames, APIs, fields, evidence, or directory conventions. When a safe access check is required, make it the first task.

## 3. Work-session scope

Plan one focused work session, not the whole remaining research program.

- If the user states an available duration, fit the plan to it.
- Otherwise assume `2–4 hours of active effort` and state the assumption.
- If the full Next Priority fits, plan it through its completion condition.
- If it does not fit, plan the smallest first slice that produces decision-relevant evidence or an independently verifiable artifact. Label both `Today's slice complete` and `Next Priority still open` in the acceptance criteria.
- Use three to six ordered tasks when work is nontrivial. Use one or two only when the priority genuinely requires less work.
- Keep each task approximately 15–120 minutes of active effort. Split a larger task at an observable checkpoint.
- Keep external waiting, approvals, downloads, review latency, or compute queue time separate from active effort.

Do not fill a time budget with low-value work. A shorter complete plan is preferable to invented activity.

## 4. Task and subtask design

Order tasks by dependency. Give every task:

1. one action verb;
2. one direct object;
3. an observable output or decision;
4. an active-effort range.

Use two to five checkbox subtasks per nontrivial task. Prefix each subtask with its parent task number, such as `T1.1`, so ownership and order remain explicit. A subtask must be executable without another planning decision. Name the source, artifact, field, comparison, command class, or question to inspect when known.

Good task: `Compare candidate task-evidence sources and record access and verifiability — 45–60 min.`

Weak task: `Research the data.`

When the project already has naming or folder conventions, use project-relative paths. When no convention is verified, describe the required artifact and state that its path must be confirmed; do not fabricate a root or file structure.

## 5. Deliverables and acceptance

List exact outputs required from the session:

- a project-relative file or updated section;
- a table with named columns;
- a command result or reproducible probe;
- a source-and-access record;
- a pass/fail finding;
- an evidence-backed decision.

Do not use vague deliverables such as `调研完成`, `模型改好`, or `实验做完`.

Acceptance criteria must be binary or directly observable. Map them to the session objective and, where possible, the Next Priority completion condition. Examples:

- at least one source has verified access method, required fields, time resolution, license condition, and a recorded probe result;
- the named test passes against the locked contract and the lifecycle issue is ready for comparable verification;
- the user receives a bounded rollback evidence summary and can answer one explicit unlock question;
- the lifecycle state invariants pass and the corrective Decision Log entry is persisted.

For a bounded decision probe, include acceptance for both outcomes: the required positive evidence is found, or the kill criterion is reached and the negative evidence needed for the declared next decision is preserved. Do not treat a negative result as an incomplete session merely because it does not support continuation.

When the work session covers only part of the priority, state exactly what today closes and what remains. Never mark the milestone or priority complete from effort alone.

## 6. Time, pitfalls, and stopping

### Estimated Time

- Estimate effort as ranges, not precise promises or calendar forecasts.
- Show a range for every numbered task and a total active-effort range.
- List external waiting separately and do not count it as productive effort.
- If uncertainty is too high, schedule a bounded discovery task first and estimate only that task.

### Common Pitfalls

List one to three risks specific to the current stage and priority. Prefer concrete drift risks such as:

- collecting aggregate evidence when task-level evidence is required;
- choosing sources whose timestamps cannot be aligned;
- beginning model or experiment work before Stage 0 feasibility is established;
- treating a successful file read as proof of data suitability;
- changing a locked semantic contract while fixing an implementation detail.

Do not fill this field with generic advice such as `be careful` or `manage time`.

### Stop Condition

Define one explicit stop for the session. Stop when the acceptance criteria for today's slice are met or the investment kill criterion triggers, even if further improvement is possible. State which adjacent work must not begin. If the time budget is exhausted first, stop at a safe atomic checkpoint, persist or report the evidence and remaining task status, and do not mark the slice complete. If the bounded task fails, preserve its decision value and route the result back to the Research Investment Controller; do not improvise a new direction.

## 7. Control-mode adaptations

### Normal Progress and Internal Iteration

Plan the minimum executable slice that completes the current priority or produces its next decisive evidence. For a fix, include implementation and comparable verification; an edit alone is not completion.

### External Rollback Pending

Plan only what is needed to support the user's unlock decision:

- consolidate the verified blocker and affected locked contract;
- identify the earliest sufficient rollback stage;
- summarize cost, benefit, downstream invalidation, and alternatives;
- present the explicit authorization decision.

Do not plan or implement the semantic remedy before authorization.

### State Reconciliation

Plan only the smallest state repair: inspect conflicts, establish evidence, append the corrective decision, update canonical state last, and verify invariants. Do not plan research work.

### Transition

Plan only minimum lock, archive, state, and next-stage initialization actions required by the state protocol. Do not mix new-stage research work into the same transition plan unless the transition has already persisted successfully.

### Closed

Use `Not applicable — lifecycle closed` for all Execution Plan subfields. Do not invent post-submission activity.

## 8. Continuation and persistence

When a saved Execution Plan exists:

1. verify it still maps to the current Next Priority and completion condition;
2. preserve completed tasks and their evidence;
3. identify blocked, incomplete, or invalidated tasks;
4. plan only the remaining first executable slice;
5. regenerate the plan when the Next Priority or Control Mode changes materially.

Do not restart completed subtasks or count them as new work. A changed filename, wording, or estimate does not erase prior evidence. A task invalidated by an upstream change must be marked invalidated rather than silently deleted.

Persist task status only when lifecycle persistence is active. The Execution Plan is operational state, not Decision Log history; log it only when it materially changes lifecycle control or triggers the kill criterion under the Decision Log rules.

## 9. Fixed output contract

Use exactly these eight subfields only when Execute mode, an explicit plan request, or Full Audit requires the plan. Do not render them in the default three-block `继续` response.

```text
Execution Plan
Objective: <one work-session outcome>
Today's Tasks:
1. <ordered task — estimated active effort>
Subtasks:
- [ ] T1.1 <executable step tied to its numbered task>
Deliverables:
- <exact artifact, result, evidence, or decision>
Acceptance Criteria:
- <binary or directly observable test>
Estimated Time: <per-task and total active-effort ranges; external waiting separate>
Common Pitfalls:
- <one to three stage-specific risks>
Stop Condition: <when today's work stops and what must not start>
```

Keep task and subtask detail sufficient for the researcher to start immediately. Do not add an optional section, tomorrow plan, backlog, or alternative plan.
