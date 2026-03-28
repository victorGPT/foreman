---
name: coordination-discovery
description: Mandatory first step before any multi-agent coordination. Use whenever entering a repository, starting a new task session, or unsure whether coordination infrastructure exists. Discovers the project coordination entry (AGENTS.md / CLAUDE.md), planning source, and execution-layer readiness. Must run before scanning, claiming, or starting any task. Also use when checking if a project is set up for agent collaboration.
---

# Coordination Discovery

Discovery-first: find the project's coordination entry, planning source, and execution-layer structure before any task-level actions. Does not claim tasks, update state, or invent planning content.

## Discovery Order

### Step 1: Find the coordination entry

Check repository root in order: `AGENTS.md` → `CLAUDE.md` → `Code.md`

- One exists: use it
- Multiple exist: ask the user which is authoritative
- None exist: ask the user which file should be the coordination entry

### Step 2: Read the entry file for declared pointers

Prefer explicit declarations over convention. Look for: planning source path, coordination root path, global execution index path, optional domain index path. Do not override declared paths with guessed paths.

### Step 3: Find the planning source (if not declared)

Check in order: `ROADMAP.md` → `roadmap.md` → `docs/ROADMAP.md` → `docs/roadmap.md` → `openspec/project.md`

Prefer exact candidates only. If none found, ask the user.

### Step 4: Find the execution layer (if not declared)

Check in order: `docs/coordination/index.yaml` → `coordination/index.yaml`

If planning source exists but coordination structure does not: status is `can_bootstrap`.

### Step 5: Check for site map (optional)

Check whether a project navigation file exists. Look for:
1. Path declared in the entry file (e.g. `site_map:` or `navigation:` field)
2. `docs/agent-site-map.md`

- Found: record the path in the output. `coordination-scan` will use it for domain routing.
- Not found: add a warning suggesting the user create one. Do not block progress — status remains `ready` and the workflow continues. Domain routing will fall back to Glob-based inference.

## Output Contract

```yaml
status: ready
entry_file: AGENTS.md
roadmap_file: ROADMAP.md
coordination_root: docs/coordination
index_file: docs/coordination/index.yaml
site_map_file: docs/agent-site-map.md
next_action: scan
missing_inputs: []
bootstrap_targets: []
warnings: []
```

`site_map_file` is `null` when not found. When null, add to `warnings`:
`"No site map found. Domain routing will use Glob inference. Consider creating docs/agent-site-map.md for faster, more accurate scans."`

**status** values: `ready` | `needs_input` | `can_bootstrap`

**next_action** values: `scan` | `ask_user` | `bootstrap`

| Status | Condition | next_action |
|---|---|---|
| `ready` | entry + planning + execution all known | `scan` |
| `needs_input` | entry or planning source unknown | `ask_user` |
| `can_bootstrap` | entry + planning known, execution missing | `bootstrap` |

Ask the user only when the coordination entry or planning source is unknown. Bootstrap when only execution-layer infrastructure is missing — never bootstrap roadmap content or business tasks.
