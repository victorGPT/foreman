---
name: task-claim
description: Use to claim an open task before writing any code. Moves a task from open to claimed, establishing visible ownership and preventing accidental overlap on the same branch. Must run before task-start. Also use when you have identified a task to work on and need to lock it so other agents do not pick it up.
---

# Task Claim

Moves a task `open → claimed`. First write step in the lifecycle. Establishes visible ownership before execution starts.

**Required inputs:** task file path + owner identifier. If task file unknown, use `coordination-scan` first.

## Read-Before-Write

1. Read the task record
2. Verify `status: open` — reject any other state
3. Verify `touches` exists and is non-empty — reject if missing or empty
4. Do not claim based on stale assumptions

## Write Rules

Set `status: claimed`, set `owner`, keep `touches` intact.

Do not: invent touches, rewrite notes, add commits, skip directly to `in_progress`.

Owner must be a stable short label (`agent-a`, `codex-main`, etc.). Do not claim anonymously.

## Index Consistency

Update the matching entry in relevant index files (global + domain) during the same operation. Reflect at least `status` and `owner`. Do not create duplicates or rewrite unrelated entries.

## Output Contract

```yaml
status: claimed
task_file: docs/coordination/tasks/ios/IOS-001.yaml
task_id: IOS-001
owner: agent-a
updated_fields:
  - status
  - owner
updated_indexes:
  - docs/coordination/index.yaml
warnings: []
next_action: start
```

**status** values: `claimed` | `rejected` | `needs_input`

| Status | Condition | next_action |
|---|---|---|
| `claimed` | task file updated, claim valid | `start` |
| `rejected` | task not open, touches missing, or already owned | `ask_user` |
| `needs_input` | owner or task file unknown | `ask_user` |

Do not auto-steal or reassign tasks. Reassignment must be explicit and outside this skill.
