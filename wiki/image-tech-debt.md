---
type: synthesis
title: "Image Pipeline Tech Debt"
date: 2026-04-10
tags: [image-pipeline, openai, tech-debt, blob-storage]
---

# Image Pipeline Tech Debt

As of April 2026, 11 Linear issues tracked under the [Image System Tech Debt](https://linear.app/arxflow/project/image-system-tech-debt-2dcc50eaa06c) project (High priority, lead: ARX SYSTEMS). An agent team prompt exists at `specs/image-tech-debt-agent-team.md`.

## Issue Map

| Ticket | Title | Priority | Blocked By | Category |
|--------|-------|----------|------------|----------|
| ARX-176 | Extract generic `callImageEdit` wrapper from openai.ts | High | — | Core refactor |
| ARX-177 | Replace thread-local `currentUsageContext` with explicit params | High | ARX-176 | Core refactor |
| ARX-178 | Add Sentry telemetry for silent Blob upload failures | High | — | Observability |
| ARX-179 | Replace console.log with structured Sentry instrumentation | Medium | ARX-176 | Observability |
| ARX-181 | Remove dead `withTransparentBg()` prompt directive | Medium | ARX-176 | Dead code |
| ARX-182 | Delete 26 MB swatch archive from git | Low | — | Repo hygiene |
| ARX-183 | Audit and resolve `editImageViaResponses` orphaned API surface | Medium | — | API surface |
| ARX-184 | Add TTL/cleanup for Blob-stored generated images | Medium | — | Storage |
| ARX-185 | Fix hardcoded `image/png` mimeType in `readPublicImage()` | Low | — | Bug |
| ARX-186 | Unify client/server asset resolution paths | Low | — | DX |
| ARX-187 | Validate `splitCompositeImage()` grid output | Low | — | Correctness |

## Priority Analysis

### Critical Path: ARX-176 (Keystone)

ARX-176 is the most impactful single issue. `openai.ts` currently has ~7 copy-paste image editing functions that differ only in prompt, quality settings, and context. Collapsing these into a generic `callImageEdit` wrapper would reduce the file from ~1,236 to ~500 lines. Three downstream tasks (ARX-177, ARX-179, ARX-181) modify the same file and must run sequentially after ARX-176.

### High Priority (Fix Now)

- **ARX-176 + ARX-177**: Together, these eliminate the thread-local `currentUsageContext` pattern (implicit global state for cost tracking) and replace it with explicit parameter passing through the new generic wrapper. This unblocks structured logging (ARX-179) and dead code removal (ARX-181).
- **ARX-178**: Silent Blob upload failures mean generated images can vanish with no trace. Sentry telemetry is a straightforward addition with immediate production visibility payoff.

### Medium Priority (Fix Soon)

- **ARX-179**: Console.log in a production image pipeline is a liability — structured Sentry instrumentation provides actual operational insight. Blocked on ARX-176.
- **ARX-181**: `withTransparentBg()` is dead code left over from a prior transparency strategy. Removing it after ARX-176 refactor is trivial.
- **ARX-183**: `editImageViaResponses` was partially fixed during [[arx-196-black-background]] (PNG output + ensureAlpha wiring), but the broader API surface audit is still needed.
- **ARX-184**: Blob-stored generated images currently have no TTL. This is the same concern as ARX-210 (image persistence) — images disappear after Vercel's default 7-day cleanup.

### Low Priority (Defer)

- **ARX-182**: 26MB swatch archive bloats the git repo but doesn't affect runtime. One-time `git filter-branch` or BFG cleanup.
- **ARX-185**: Hardcoded mimeType in `readPublicImage()` — functional for current PNGs, breaks if non-PNG assets are added.
- **ARX-186**: Client/server asset resolution paths diverge (`resolveAssetUrl` was removed in ARX-198, but server-side patterns vary). DX improvement, no user-facing impact.
- **ARX-187**: `splitCompositeImage()` grid output validation — defensive correctness check, no known failures.

## Execution Strategy

The agent team prompt splits work into two parallel tracks:

1. **core-refactor** (Opus): ARX-176 → 177 → 181 → 179 → 183 — sequential on `openai.ts`
2. **storage-assets** (Sonnet): ARX-178, 185, 187, 184, 182, 186 — independent tasks on `image.ts`/`storage.ts`/assets

File ownership is disjoint, so both tracks run concurrently. Lead verifies with a 13-step checklist including Linear status sync.

## Connections

- ARX-184/ARX-210 overlap — Blob TTL cleanup is tracked in both Image Tech Debt and separately as a standalone project. See memory `project_image_persistence_arx210.md`.
- ARX-183 partially addressed by [[arx-196-black-background]] (edit step wired into ensureAlpha), but API surface audit remains.
- The `readPublicAsset()` utility (see [[image-pipeline-patterns]]) was a hotfix that predates this tech debt project — ARX-186 would formalize the asset resolution unification.

## Sources

- Claude Code memory: `project_image_tech_debt.md`
- [[image-generation-pipeline]], [[arx-196-black-background]], [[image-pipeline-patterns]]
