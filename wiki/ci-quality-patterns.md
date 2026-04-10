---
type: pattern
title: "CI and Code Quality Rules"
tags: [ci, testing, sentry, claude-code, tooling]
confidence: proven
---

# CI and Code Quality Rules

Accumulated quality gates and CI rules. Each prevents a specific class of production failure.

## Rule: ESLint Import Sort After Every Edit

After adding or reordering imports in any file, run `pnpm --filter=@arxflow/web exec eslint --fix <file>` before committing.

**Why:** The `simple-import-sort` ESLint plugin enforces strict import ordering. The pre-commit hook doesn't auto-fix this. CI lint fails with "Run autofix to sort these imports!" First hit on HatAppCore.tsx when adding the EditStep import (ARX-141).

## Rule: PostToolUse Quality Hook

A PostToolUse hook at `.claude/hooks/post-edit-quality-check.sh` runs `tsc --noEmit` and `eslint` after every Edit/Write on `.ts/.tsx` files. Returns `decision:"block"` with errors so Claude fixes them immediately.

**Why:** Catches lint and type errors at edit time instead of commit time. The pre-commit gate still exists as a final safety net.

**Scope:** Triggers on Edit|Write, skips non-TS files and files outside `apps/web` or `apps/shopify-admin`. 60s timeout. PostToolUse has intentionally split matchers: `Edit|Write` (quality checks) vs `Edit|Write|MultiEdit` (mutation log only). MultiEdit skips quality checks because it's bulk rename.

## Rule: Storybook Mock Sync

When renaming or deleting exports from `apps/web/src/app/actions/image.ts`, also update `.storybook/mocks/image-actions.ts`.

**Why:** Storybook uses Vite/Rollup (not Webpack), and the mock file is aliased as the module replacement. Rollup fails hard on missing named exports -- unlike Jest mocks which silently pass. The `chromatic.yml` CI job runs `build-storybook` which catches this.

**How to apply:** After any rename/delete of exports in server action files, grep `.storybook/mocks/` for the old name.

## Rule: 4-Path Test Mandate

Every implementation must include tests covering 4 paths:

1. **Happy path** -- expected inputs produce expected output
2. **Sad path** -- invalid input, auth failures, quota exhaustion
3. **Edge cases** -- boundaries, empty collections, concurrency
4. **Silent failures** -- no swallowed exceptions, no catch-all fallbacks that hide bugs

**Why:** Test suites typically cover happy + sad but rarely verify that error handling actually *surfaces* errors. Silent failures (swallowed exceptions, catch-all fallbacks, empty returns in error paths) are the #1 source of production bugs that pass CI.

This mandate is structurally baked into [[agent-team-patterns]] -- every generated plan includes it, and the final validation task checks for it.

## Rule: Never 100% Sentry Sampling in Production

Never set Sentry `tracesSampleRate` or `replaysSessionSampleRate` to `1.0` in production.

**Why:** The Sentry tunnel (`tunnelRoute: "/monitoring"` in `next.config.ts`) proxies all telemetry through the Next.js app. At 100% sampling on the Concho storefront, every page view sent full traces + session replays, overwhelming Sentry ingest and producing visible 429 errors in the customer's browser console.

**Correct values:** `0.1` (10%) for traces and session replays. Keep `replaysOnErrorSampleRate: 1.0` so errors always capture full context. Across `instrumentation-client.js`, `sentry.server.config.js`, `sentry.edge.config.js`. Fixed in ARX-140 (PR #163).

## Rule: Prisma Mock Ripple Effect

When changing a Prisma method on a model (e.g., `findFirst` -> `findUnique`), grep for ALL test mocks of that model across test files. Every test that mocks the prisma object must include the new method.

**Why:** In PR #191's /simplify pass, changing `findFirst` to `findUnique` for the idempotency check required updating 4 test files. `order-sentry.test.ts` was missed initially -- only surfaced as a CI failure.

**How to apply:** After changing any Prisma method, run: `grep -r "findFirst\|findUnique" apps/web/src/app/actions/__tests__/`. When `findUnique` serves multiple roles (idempotency vs lookup), the mock needs to dispatch on the `where` clause shape.

## Rule: No Fire-and-Forget

Always await async operations, capture errors to Sentry, never silently swallow. Tracked as ARX-208.

**Why:** Unwaited promises that throw silently lose errors. In production, this means bugs that produce no signal -- no Sentry alert, no log, no visible failure. The operation just doesn't happen and nobody knows.

**How to apply:** Every `async` call gets `await`. Error paths get `Sentry.captureException()`. Cost tracking and analytics calls are designed as fire-and-forget by convention (`trackApiUsage()`, `sendAmplitudeEvent()`) but even those have internal try/catch that logs to Sentry.

## Rule: Weekly Audit Hooks Architecture

As of April 2026, 7 hooks are wired in `.claude/settings.json`:

| Hook | Trigger | Purpose |
|------|---------|---------|
| Stop (ui-stop-gate) | Stop | Blocks completion if component files changed without test updates |
| SessionStart | session-start.sh | Primes context (beads, memories) |
| PreToolUse/Bash | pre-commit-gate | Safety check before commits (60s timeout) |
| PostToolUse/Edit\|Write | ui-verify-reminder, anti-mock-check | Quality gates on file edits |
| PostToolUse/Edit\|Write\|MultiEdit | log-mutation | Mutation log for all file changes |
| PostToolUse/Agent | subagent-quality-check | Quality gate on subagent output |

## Sources

- Memory: `feedback_eslint_import_sort.md`
- Memory: `feedback_post_edit_quality_hook.md`
- Memory: `feedback_storybook_mock_sync.md`
- Memory: `feedback_test_coverage_4path.md`
- Memory: `feedback_sentry_sampling.md`
- Memory: `feedback_prisma_mock_ripple.md`
- Memory: `feedback_no_fire_and_forget.md` (MEMORY.md entry, file missing)
- Memory: `project_weekly_audit_fixes.md`
