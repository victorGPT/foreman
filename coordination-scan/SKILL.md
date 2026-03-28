---
name: coordination-scan
description: Use to check what tasks are available, who is working on what, and which file areas are currently occupied. This is the go-to skill for situational awareness — run it before picking up work, after completing a task, or whenever you need to know the current project task landscape. Read-only; does not modify any files. Also use when checking for touch conflicts before claiming a task on the same branch.
---

# Coordination Scan

Read-only. Answers: what can be picked, what is already owned, which `touches` to avoid, which task files to open next. Runs after discovery is `ready` or bootstrap is complete.

**Required input:** known coordination root path. If unknown, rerun `coordination-discovery`.

## Read Order

### Step 1: Discover available domains (free)

`Glob("docs/coordination/indexes/*.yaml")` — returns domain index filenames with zero file reads. Use these names to know which domains exist (e.g. `ios.yaml`, `mac.yaml` → domains: ios, mac).

**Conflict check shortcut:** To check for active tasks only, use `Glob("<coordination_root>/tasks/<domain>/active/*.yaml")` where `coordination_root` comes from the discovery result. This returns only claimed/in_progress tasks without reading any file. Done tasks live in `done/` and are irrelevant for conflict detection.

### Step 2: Identify your domain from context

If discovery returned a `site_map_file`, read it to get the domain → directory mapping. Use those mappings to match the current task context to a domain.

If no site map is available, infer from context:
- file paths or task description mentioning iPhone/HealthKit → **ios**
- file paths or task description mentioning Mac/SQLite/store → **mac**
- file paths or task description mentioning sync/transport → **sync**
- cross-cutting or unclear → fall back to global index

### Step 3: Read the domain index only

Read `docs/coordination/indexes/<domain>.yaml` directly. Do not read the global index when the domain is clear — it contains all domains and costs proportionally more context.

**Fall back to global index** (`docs/coordination/index.yaml`) only when:
- domain cannot be determined from context
- no domain indexes exist (Glob returned empty)

### Step 4: Task records — stop at index level

Read a task record only if: the user asks about a specific task, a conflict check requires it, or the next step clearly needs it. Index data is sufficient for most scans.

Scan results are navigation only. Re-read the task record before any write or decisive claim action.

## Classification

- `status: open` → available
- `status: claimed` or `in_progress` → active, unavailable by default
- `status: done` → historical only, exclude from available/active lists

## Touch Conflict Check

If an intended touch set is provided: compare against active task `touches`, report overlapping paths only. Do not infer safe overlap from similar-looking paths.

If no touch set provided: report active tasks and their surfaces; let the caller decide.

## Output Contract

```yaml
status: scanned
index_file: docs/coordination/index.yaml
domain_index_file: null
available_tasks:
  - id: IOS-002
    title: HealthKit permission flow
    path: docs/coordination/tasks/ios/IOS-002.yaml
active_tasks:
  - id: IOS-001
    status: in_progress
    owner: agent-a
    touches:
      - ios/Auth/LoginView.swift
    path: docs/coordination/tasks/ios/IOS-001.yaml
touch_conflicts: []
suggested_next_paths:
  - docs/coordination/tasks/ios/IOS-002.yaml
warnings: []
```

**status** values: `scanned` | `needs_input`

`suggested_next_paths` priority: available tasks in target area → available tasks with no touch conflict → active task records only if conflict inspection is needed. Do not suggest every task file.
