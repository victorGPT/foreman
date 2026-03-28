---
name: agent-foreman
description: Use when coordinating multi-agent task work in a repository with shared execution state, especially for discovery-first setup, same-branch task ownership, execution-layer scanning, and task handoff across clean-context agents.
---

# Agent Foreman

Top-level entry for the Agent Foreman workflow. Tells you which skill to run next; does not replace the underlying skills.

Principle: discover first → scan second → claim before code → complete with evidence.

## Routing Rules

1. Run `coordination-discovery`
2. If result is `can_bootstrap`, run `coordination-bootstrap`
3. Run `coordination-scan`
4. If taking new work, run `task-claim`
5. When execution begins, run `task-start`
6. When scoped work is done with commits, run `task-complete`

## Skills

1. [`coordination-discovery`](/Users/victor/.agent/skills/coordination-discovery/SKILL.md)
2. [`coordination-bootstrap`](/Users/victor/.agent/skills/coordination-bootstrap/SKILL.md)
3. [`coordination-scan`](/Users/victor/.agent/skills/coordination-scan/SKILL.md)
4. [`task-claim`](/Users/victor/.agent/skills/task-claim/SKILL.md)
5. [`task-start`](/Users/victor/.agent/skills/task-start/SKILL.md)
6. [`task-complete`](/Users/victor/.agent/skills/task-complete/SKILL.md)

## Boundary Rules

Agent Foreman does not introduce a separate source of truth. Project rules live in the coordination entry. Task truth lives in task records. Indexes are navigation only.

## Same-Branch Default

- treat `touches` as the soft-lock field
- treat `claimed` and `in_progress` tasks as unavailable by default
- re-read the task record before any write or decisive claim action
