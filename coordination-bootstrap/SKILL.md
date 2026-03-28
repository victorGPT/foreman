---
name: coordination-bootstrap
description: Use after coordination-discovery returns can_bootstrap. Initializes the execution-layer coordination structure (index files, task directories) when the planning source exists but coordination infrastructure is missing. Creates structure only — never invents tasks or roadmap content. Also use when scan fails because the coordination root or index does not exist yet.
---

# Coordination Bootstrap

Creates execution-layer structure only. Does not invent tasks, business priorities, or roadmap content. Runs after `coordination-discovery` returns `can_bootstrap`.

**Required inputs:** known planning source + known coordination root or index location.

If these are missing, stop and rerun `coordination-discovery`.

## What to Create

**Always if missing:** coordination root directory, global execution index YAML, task records root directory.

**Only when declared or requested:** domain index directories, per-domain index YAMLs, per-domain task directories. Do not invent domains.

## Default Structure

Use declared paths first. If only the coordination root is known:

```text
<coordination-root>/
  index.yaml        # content: "tasks: []"
  indexes/
  tasks/
```

With known stable domains, add:

```text
  indexes/<domain>.yaml   # content: "tasks: []"
  tasks/<domain>/
    active/         # claimed or in_progress task records
    done/           # completed task records
```

Rules: do not overwrite existing files without explicit user approval; do not create placeholder task records.

## Output Contract

```yaml
status: bootstrapped
coordination_root: docs/coordination
index_file: docs/coordination/index.yaml
created_paths:
  - docs/coordination
  - docs/coordination/index.yaml
skipped_paths: []
next_action: scan
warnings: []
```

**status** values: `bootstrapped` | `already_present` | `needs_input`

**next_action** values: `scan` | `ask_user`

| Status | Condition | next_action |
|---|---|---|
| `bootstrapped` | at least one file/dir created | `scan` |
| `already_present` | structure already exists, nothing created | `scan` |
| `needs_input` | planning source or coordination root unknown | `ask_user` |
