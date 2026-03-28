---
name: task-complete
description: Use after finishing a task's scoped work and committing the results. Moves a task from in_progress to done with handoff conclusions and 1-3 key commit references. Run this before moving on to the next task so the completed work is visible and traceable by future agents.
---

# Task Complete

Moves a task `in_progress → done`. Closes with handoff conclusions and key commit anchors.

**Required inputs:** task file path + final handoff conclusions for `notes` + `commit_refs` with 1–3 key commit hashes. If task file unknown, use `coordination-scan` first.

## Read-Before-Write

1. Read the task record
2. Verify `status: in_progress` — reject any other state
3. Verify `touches` exists and is non-empty
4. Verify `notes` are conclusion-oriented
5. Verify `commit_refs` has 1–3 entries

## Write Rules

Set `status: done`, keep `touches`, write `notes` and `commit_refs`.

Move the task file from `active/` to `done/` in the same operation:
```
<coordination_root>/tasks/<domain>/active/TASK-ID.yaml
→ <coordination_root>/tasks/<domain>/done/TASK-ID.yaml
```

Update the `path` field in all relevant indexes to reflect the new location.

Do not: record every historical commit, write process logs, complete without evidence, reopen or reassign.

## Notes Rules

Must contain current, still-valid handoff conclusions only. Use prefixes: `DECISION:` `NEXT:` `CAUTION:` `BLOCKED:`

Good: `DECISION: Login shell and entry flow are complete.`
Bad: `I spent three hours trying multiple routing options...`

## Commit Reference Rules

1–3 key commit hashes only. Point to: main implementation commit, important follow-up fix, final cleanup. Do not mirror the full git history.

## Index Consistency

Update relevant index entries (global + domain) during the same operation. Reflect at least `status`.

## Output Contract

```yaml
status: completed
task_file: docs/coordination/tasks/ios/IOS-001.yaml
task_id: IOS-001
updated_fields:
  - status
  - notes
  - commit_refs
updated_indexes:
  - docs/coordination/index.yaml
warnings: []
next_action: scan
```

**status** values: `completed` | `rejected` | `needs_input`

| Status | Condition | next_action |
|---|---|---|
| `completed` | task is now done | `scan` |
| `rejected` | not in_progress, notes invalid, or commit_refs missing/out of range | `ask_user` |
| `needs_input` | notes or commit_refs missing | `ask_user` |
