---
name: task-start
description: Use after claiming a task to signal that real execution has begun. Moves a task from claimed to in_progress and records initial execution conclusions in notes. Must run before writing implementation code so other agents can see that work is actively underway and what has been decided so far.
---

# Task Start

Moves a task `claimed → in_progress`. Distinguishes reservation from actual execution.

**Required inputs:** task file path + owner identifier + initial execution conclusions for `notes`. If task file unknown, use `coordination-scan` first.

## Read-Before-Write

1. Read the task record
2. Verify `status: claimed` — reject any other state
3. Verify `owner` matches the provided owner — reject if mismatch
4. Verify `touches` exists and is non-empty

## Write Rules

Set `status: in_progress`, keep `owner` and `touches`, write `notes`.

Do not: change owner, remove touches, add commit refs, skip directly to `done`.

## Notes Rules

`notes` is required. Must contain current, still-valid execution conclusions only — not a process diary.

Use prefixes: `DECISION:` `BLOCKED:` `NEXT:` `CAUTION:`

Good: `DECISION: Login shell uses AuthCoordinator entry point.`
Bad: `I first tried A, then B failed, then I thought maybe C...`

At least one note entry required. No chat transcripts.

## Index Consistency

Update relevant index entries (global + domain) during the same operation. Reflect at least `status` and `owner`.

## Output Contract

```yaml
status: started
task_file: docs/coordination/tasks/ios/IOS-001.yaml
task_id: IOS-001
owner: agent-a
updated_fields:
  - status
  - notes
updated_indexes:
  - docs/coordination/index.yaml
warnings: []
next_action: execute
```

**status** values: `started` | `rejected` | `needs_input`

| Status | Condition | next_action |
|---|---|---|
| `started` | task is now in_progress | `execute` |
| `rejected` | not claimed, owner mismatch, or notes invalid | `ask_user` |
| `needs_input` | owner or notes missing | `ask_user` |
