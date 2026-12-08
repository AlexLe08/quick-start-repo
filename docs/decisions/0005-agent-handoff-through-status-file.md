# 0005: Agents hand off through `docs/status.md`, on branches named for the agent

Status: Accepted · 2026-12-08

## Context

Alex's Multi-AI Workflow Setup Plan (2026-12-08) adds other coding agents
beside Claude Code: Codex CLI as a backup and second reviewer, and free
tools (Antigravity CLI, a local model through Ollama) for small jobs. A
usage limit can stop one agent mid-task, and the next one has to carry
on without the first one's conversation. Codex and Antigravity CLI both
read `AGENTS.md` ([decision 0002](0002-agents-md-for-ai-instructions.md)),
so it can hold the handoff rules for all of them. Until now branches were
named by type only (`feat/…`, [decision 0001](0001-small-prs-squash-only.md)),
so a branch didn't say which agent made it.

## Decision

Agents hand off through files, not to each other: `docs/status.md` says
where the work stands and is updated in every commit, each agent reads it
and its issue before starting, works on a branch named for itself
(`<agent>/<type>-<what>`, such as `claude/feat-dark-mode`), and opens a
PR without merging it, unless the project's `Merges:` line says `agents`
([decision 0004](0004-who-merges-is-per-project.md)). Issues for agents
carry an `agent:claude`, `agent:codex` or `agent:free` label.

**Why:** TODO(Alex)

## Consequences

- Any agent can resume a stopped task from `docs/status.md` and the
  branch, in one prompt.
- The branch name shows which agent made a PR, which helps review and the
  weekly status check.
- `docs/status.md` changes in almost every commit, so two branches open
  at once both change it and the second to merge has a conflict there to
  resolve. If that happens often, one file per branch would avoid it.
- Branch names no longer follow decision 0001's `<type>/…` for agents'
  branches; a branch made by hand still does.
- Labels aren't copied from a template, so each new repository creates
  them once ([GitHub setup](../github-setup.md)).
