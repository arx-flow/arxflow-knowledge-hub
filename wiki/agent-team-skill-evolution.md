---
type: decision
title: "Agent Team Skill Evolution"
date: 2026-04-08
status: active
tags: [agent-teams, claude-code, tooling]
superseded_by: ""
---

# Agent Team Skill Evolution

## Context

The `/plan_w_agent_team` command took ~10 minutes to produce a 462-line spec. Most of that time was Opus regenerating ~110-120 lines of identical boilerplate per spec (tool reference, hard rules, monitoring loop, per-teammate protocol) plus reading 3 separate reference files, plus always running exploration even for well-scoped tasks.

## Decision

Converted the command to a skill, extracted shared boilerplate into a runtime rules file, merged reference files, and made exploration conditional. Total: ~10 min -> ~4-5 min per spec generation.

### Changes

1. **Boilerplate extraction** -- 76-line `team-runtime-rules.md` file at `.claude/commands/references/` with `{TEAM_NAME}` and `{WORKTREE_PATH}` placeholders. Generated specs reference this file instead of embedding ~110-120 lines of boilerplate. Saves ~2-3 min per spec.

2. **Conditional exploration** -- Skips Explore agents when the prompt already specifies files/components. Saves ~3-5 min for well-scoped tasks. Exploration still runs for vague requirements.

3. **Merged references** -- 2 file reads instead of 3. `agent-team-tools.md` absorbed into `agent-team-patterns.md`. Saves ~15s.

4. **Converted to skill** -- Entry point at `.claude/skills/plan-w-agent-team/SKILL.md` (78 lines, `model: opus`). Better auto-discovery than a command file.

### File Layout (as of April 2026)

| File | Lines | Purpose |
|------|-------|---------|
| `.claude/skills/plan-w-agent-team/SKILL.md` | 78 | Entry point, Opus model |
| `.claude/commands/references/team-runtime-rules.md` | 76 | Shared boilerplate with placeholders |
| `.claude/commands/references/agent-team-patterns.md` | ~60 | 5 patterns + tool quick reference |
| `.claude/commands/references/agent-team-plan-format.md` | ~50 | Plan template |

### Deleted

- `.claude/commands/plan_w_agent_team.md` -- replaced by skill
- `.claude/commands/references/agent-team-tools.md` -- merged into patterns

### Superseded but still exists

`~/.claude/skills/agent-team-prompt/` (545-line user-level skill) -- the project skill overrides it in this repo.

## Alternatives Considered

- **Keep command, just trim** -- still re-generates boilerplate each time. Savings capped at ~1 min.
- **Full template engine with variables** -- over-engineered for the problem. Placeholder notation in a referenced file achieves the same result.

## Consequences

- Spec generation is 2-2.5x faster.
- The 4-path test mandate (see [[agent-team-patterns]]) is now structurally baked into every generated plan via the plan format template.
- Any changes to team protocol or tool reference only need updating in one file (`team-runtime-rules.md`), not every generated spec.

## Sources

- Memory: `project_agent_team_command_consolidation.md`
