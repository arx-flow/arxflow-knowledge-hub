---
type: pattern
title: "Agent Team Operational Rules"
tags: [agent-teams, claude-code, tooling, testing]
confidence: proven
---

# Agent Team Operational Rules

Hard-won rules for orchestrating Claude Code agent teams. Every rule here comes from a production failure or wasted hours.

## Rule: Natural Language Imperatives for Tool Calls

Agent team prompts MUST use natural language imperatives. Pseudo-code like `TeamCreate({ team_name: "x" })` is treated as documentation text -- Claude won't call the tool.

**Why:** Claude interprets tool calls from reasoning, not function-call syntax in prompts. Pseudo-code looks like a code example to explain, not an instruction to execute.

- WRONG: `TeamCreate({ team_name: "x", description: "y" })`
- CORRECT: `Use the TeamCreate tool. Set team_name to "x" and description to "y".`
- Applies to ALL team tools: TeamCreate, TaskCreate, TaskUpdate, TaskList, SendMessage, TeamDelete, and Agent with team_name.

## Rule: Prompt Brevity -- Under 120 Lines

Team lead prompt: 60-80 lines max. Teammate prompts: 10-15 lines each, inlined. Communication protocol: one line per teammate.

**Why:** A 333-line prompt caused Claude to read it as a wall of documentation and lose focus on tool invocations. Trimming to ~100 lines made tool call instructions prominent.

- Reference the plan file for full context instead of duplicating details in the prompt.
- Use tables for task creation instead of paragraphs.
- Lead monitoring loop: 4-5 bullet points max.

## Rule: Sequential Pipeline for API Rewrites

Three-agent sequential pipeline (core-rewriter -> migrator -> validator) for any "rewrite API + update consumers" task. Spawn all agents at once with `run_in_background: true` -- blocked agents poll TaskList and self-activate when unblocked.

**Why:** API surface must exist before consumers can migrate; all files must be updated before validation. First proven on the [[amplitude-overhaul]] (41->11 events).

- Shut down each agent immediately after their phase completes to free resources.
- Lead does spot-checks between phases (interface count, grep for old names) before letting the next phase proceed.
- `implementer` subagent type works for mechanical migration; `general-purpose` for core rewrite and validation.

## Rule: Exclusive File Ownership

Maximize parallelism by eliminating cross-teammate file dependencies. Two teammates with exclusive file ownership and no cross-deps can complete work in parallel with zero conflicts.

**Why:** Mirror contracts (like bridge messages) can be implemented independently on each side. Proven on the cart-add agent team (10 tasks, zero conflicts).

## Rule: Worktree + Bundle Constraints

When teams work in git worktrees, verify critical build/config files match the latest dev versions before spawning teammates. Copy updated files in if needed.

**Why:** A worktree branch predating a `build.mjs` change caused a teammate to waste ~25 minutes optimizing bytes against a stale gate (raw bytes vs gzip). Key files to check: build scripts, test configs, CI configs.

Bundle size (e.g., Shopify's 10KB gzip limit) is a **design constraint**, not just a post-hoc check. Budget new features by removing equivalent bytes elsewhere.

## Rule: Field-Level Contract Validation

When two teammates independently implement both sides of a shared contract (e.g., a postMessage protocol), the lead MUST verify field-level compatibility before marking complete. Both sides passing unit tests independently does NOT guarantee integration works.

**Why:** On the cart-ack team, one teammate compacted mid-task and stripped `timestamp` and `error` from the ACK payload to save bytes. The other side's validator (`isFiniteNumber(value.timestamp)`) would have silently rejected every ACK -- turning the entire feature into a silent no-op. Both sides' unit tests passed independently.

**How to apply:** After both teammates complete, grep the shared type/const name across both codebases and diff the field sets. Add a verification step to agent team prompts.

## Rule: Type Cascade -- Grep All Consumers

When an agent team removes fields from a shared type, every consumer of that type breaks -- but those consumers may not be in any teammate's exclusive file ownership.

**Why:** The Stripe Checkout agent team had order-pipeline remove billing fields from OrderState, but HatStore.ts, HatAppCore.tsx, and 3 test files that consumed OrderState weren't assigned to anyone. Lead verification caught 11 files of cascading breakage.

**How to apply:** When planning file ownership, grep for all consumers of any type being modified. Either assign consumer files to the teammate doing the type change, or explicitly document them as "lead will fix in verification." Existing test mocks for refactored functions won't cover new dependencies -- expect to add missing mocks.

## Rule: Think Agents First

Before starting manual work, check the agent inventory in CLAUDE.md. For any task touching 3+ files or requiring exploration, consider spawning a subagent or using an agent team.

**Why:** 16 agents and 18 skills existed but went unused for an entire week while manual work proceeded.

## Rule: Scout Phase for Large Branches

Add a scout/scan phase (task 0) before implementation teammates on branches with 20+ files changed. Scout is read-only, blocks all other tasks.

**Why:** Implementation teammates waste context discovering broken imports, type mismatches, and stale references mid-task. A scout catches these upfront. First used on stripe-final-pass (131 files, 30 commits).

**Scout output:** `specs/scout-report.md` with sections: baseline health, broken imports, unused exports, type boundary issues, env var audit, schema-to-code alignment, dead code/TODO/console statements.

- Scout runs on `sonnet` model (exploration, not implementation).
- Each teammate's prompt includes "read specs/scout-report.md before starting."
- Lead reads scout report and messages teammates about findings relevant to their work.

## Rule: Test Gap Analysis After Completion

Teammates write happy path + basic sad path tests but miss silent failure paths. After team verification passes, read every test file and ask: "what inputs cause silent wrong behavior?"

**Why:** Network errors (fetch throws), silent data corruption (parseInt on GID strings), and NaN serialization were all missed by teammates following the plan literally.

Focus on serialization boundaries and type coercion.

## Rule: 4-Path Test Mandate

Every agent team must write tests covering 4 paths: happy, sad, edge cases, and silent failures. This is structural -- generated into every plan, not left to teammate discretion.

1. **Happy path** -- expected inputs produce expected output
2. **Sad path** -- invalid input, auth failures, quota exhaustion
3. **Edge cases** -- boundaries, empty collections, concurrency
4. **Silent failures** -- no swallowed exceptions, no catch-all fallbacks that hide bugs

See [[ci-quality-patterns]] for the broader CI rules this feeds into.

## Sources

- Memory: `feedback_agent_teams_tool_invocation.md`
- Memory: `feedback_agent_teams_prompt_brevity.md`
- Memory: `feedback_agent_team_sequential.md`
- Memory: `feedback_agent_team_cart_add.md`
- Memory: `feedback_agent_team_contract_validation.md`
- Memory: `feedback_agent_team_billing_cascade.md`
- Memory: `feedback_think_agents_first.md`
- Memory: `feedback_scout_phase_pattern.md`
- Memory: `feedback_test_coverage_4path.md`
