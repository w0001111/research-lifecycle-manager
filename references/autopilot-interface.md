# Autopilot Interface and Output Modes

Keep user input minimal after explicit invocation. Internal lifecycle complexity belongs in the Skill and persistent state, not in the prompt or default response. Require `$research-lifecycle-manager` in the current user message every time; do not infer continued activation from conversation history.

## Contents

1. Intent inference
2. Zero-configuration project recovery
3. Autopilot behavior
4. When user input is required
5. Default three-block output
6. Execute mode
7. Full Audit mode

## 1. Intent inference

After removing the explicit `$research-lifecycle-manager` invocation marker, interpret the remaining short request without asking the user to choose a research dimension:

- `$research-lifecycle-manager 接管 <path>` — initialize or recover the named project, determine the earliest unresolved gate, and enter Autopilot Decision mode.
- `$research-lifecycle-manager 继续` — recover state and evidence changes, reassess value, and return the current decision.
- `$research-lifecycle-manager 执行` — execute one bounded slice of the currently approved commitment after revalidation.
- `$research-lifecycle-manager 完整审计` — show the full lifecycle control record without changing research direction merely because details were requested.
- `$research-lifecycle-manager 评估这个想法: ...` — route and evaluate the proposal against the current commitment without assuming it should displace work.

When the user explicitly invokes the Skill with a project but no subcommand, default to `继续`. Do not require the user to say whether to inspect novelty, theory, data, algorithms, experiments, writing, or submission. When the invocation marker is absent, do not apply this interface even if the wording resembles a supported subcommand.

## 2. Zero-configuration project recovery

Resolve project context in this order:

1. explicit project path in the current request;
2. project state already associated with the conversation;
3. `.research-lifecycle/lifecycle-state.md` in the current project or its ancestors;
4. the narrowest project root containing the supplied primary artifact.

Do not broadly scan unrelated home directories. If more than one plausible Project ID remains, ask one concise identity question and do nothing else.

On first takeover, inspect available artifacts and initialize state without asking the user to enumerate them when the workspace is readable. On later calls, inspect artifacts changed after the recorded evidence boundary before relying on the old decision.

## 3. Autopilot behavior

For `继续`:

1. recover and reconcile state;
2. inspect material evidence changes;
3. determine the earliest unresolved stage gate and current readiness map;
4. derive the relevant research surface automatically from the active stage;
5. generate and lifecycle-filter candidate investments internally;
6. apply the Research Investment Controller, including the `do not invest now` baseline;
7. commit work only for `Invest Now`, `Conditional Go`, a required state repair, transition, or user decision;
8. persist material decision changes;
9. return only the default three-block output.

Do not create work merely to avoid returning Stop, Defer, or Reject. Do not ask `你想让我看什么？` when the lifecycle state determines the relevant surface.

## 4. When user input is required

Ask the user only when at least one applies:

- project identity or evidence boundary remains materially ambiguous;
- a locked stage must be unlocked or rolled back;
- two strategic branches have comparable value and encode different research goals or boundaries;
- an external submission, communication, purchase, paid dataset, account application, credential, sensitive access, or permission decision is required;
- the user must accept a Stage 0 or Stage 1 lock, or authorize submission;
- a missing artifact cannot be inspected from the available workspace and materially changes the decision.

Ask at most the smallest decision needed. Continue all safe read-only assessment first.

## 5. Default three-block output

Produce exactly these three top-level blocks for takeover, continue, and proposal evaluation. Keep the response short enough to scan without hiding the decisive evidence.

```text
Research Readiness
Current gate: Stage <0-7> — <name>; <Ready | Not Ready | Unverified>
Readiness map: Direction <status> | Problem <status> | Theory <status> | Algorithm <status> | Data & Evidence <status> | Experiment <status> | Manuscript <status> | Submission <status>
Confidence: High | Medium | Low — <reason>
Critical blocker: <one blocker or None>

Investment Decision
Candidate: <one candidate or None>
Decision: Invest Now | Conditional Go | Defer | Reject | Stop | User Decision Required
Research ROI: Decisive | Strong | Marginal | Negative | Unverified
Effort: <active-effort range; external waiting separate>
Why: <gate leverage, information value, opportunity cost, and evidence>
If successful: <observable consequence>
If unsuccessful: <Continue | Pivot | Pause | Rollback Pending | Stop and evidence consequence>
Cheapest alternative: <one alternative or None>
Kill criterion: <bounded stop rule or Not applicable>

Critical Path
Submission distance: <earliest unresolved gate and condition-based path to submission; no maturity percentage>
Now: <one committed next move, user decision, or stop state>
Then: <condition-based next gate, not a task backlog>
Do not: <one to three prohibited diversions>
Stop when: <current commitment or lifecycle stopping condition>
```

For a bounded decision probe, `Then` must cover both result branches. State what decision follows success and what decision follows kill-triggered negative evidence. Do not write a success-only path such as `only after a valid source is found`; bounded failure must also reach its declared Go/No-Go, Pivot, Pause, Rollback Pending, or Stop decision. If failure pauses work, state the reactivation trigger rather than saying only `reassess`.

Use these readiness-map statuses only:

- `✓ Locked` — the lifecycle stage exited with evidence and is locked.
- `△ Provisional` — relevant artifacts or partial evidence exist but the stage is active, unverified, or not locked.
- `× Blocked` — a known failed or missing mandatory condition prevents progress.
- `— Not reached` — the lifecycle has not reached the stage; a later-looking artifact does not change this.
- `↺ Invalidated` — a prior stage result was invalidated by user-authorized unlock.
- `✓ Closed` — Stage 7 submission and archive are complete.

Map `Data & Evidence` and `Experiment` from Stage 0 feasibility and Stage 4 evidence as appropriate. Never mark a later dimension `✓` merely because a draft, model, code file, or result exists before its stage locks.

Do not output a global maturity percentage, predicted score increase, numerical ROI, or acceptance probability.

## 6. Execute mode

For `执行`:

1. recover state and verify the investment decision is not stale;
2. proceed only for `Invest Now` or `Conditional Go`, or for mandatory reconciliation/transition work already authorized;
3. read the Execution Planner and compile the smallest bounded slice if no valid plan exists;
4. perform safe in-scope work using available tools and evidence;
5. stop at acceptance criteria, kill criterion, permission boundary, or time boundary;
6. persist task evidence and rerun the investment decision;
7. return the same three blocks, placing completed work and the new decision in `Critical Path`.

Do not execute Deferred, Rejected, Stop, or unauthorized rollback work. Request authority only when the user-input rules require it.

## 7. Full Audit mode

Activate only when the user explicitly asks for a complete audit, state repair evidence, handoff, or detailed explanation. Show:

1. Project Vision and evidence boundary;
2. Current Stage, Control Mode, milestones, checklist Completion, and exit gate;
3. lifecycle readiness map and confidence;
4. up to three current blockers and lifecycle issues;
5. current investment candidate, all decision dimensions, decision, commitment effect, alternative, failure consequence, and kill criterion;
6. Next Priority and completion condition when a commitment exists;
7. current Execution Plan when one is active;
8. Allowed, Forbidden, Research Debt disposition, transition condition, persistence status, and Stop Advice.

Full Audit may expose internal detail but must not assign a lifecycle quality score or replace Reviewer output. End with the same decision shown in the default view; detail must not change the decision by itself.
